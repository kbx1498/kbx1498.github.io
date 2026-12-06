---
title: "Canvas로 고른 영역만 정사각형으로 자르고 테스트하기"
date: 2026-12-06 12:00:00 +0900
categories: [Frontend, React]
tags: [canvas, typescript, testing, node-test, zipfit]
---

[지난 글](/posts/profile-crop-dialog/)에서 만든 팝업은 사용자가 고른 영역(`x`, `y`, `width`, `height`)만 알려준다. 이번 글은 그 영역으로 **실제 이미지를 잘라 업로드하는 부분**과, 좌표 계산을 테스트한 이야기다.

## 무엇을 만들어야 했나

- 고른 영역을 잘라 **512px 정사각형 JPEG**로 만든다. 아바타는 원형으로 보이니까 정사각형 하나면 충분하다.
- 원본이 4000px이어도 512px로 줄여서 올린다. 업로드 용량이 줄어든다.
- 투명한 PNG를 JPEG로 바꾸면 투명한 부분이 검게 나오기 때문에 흰 배경을 깔아야 한다.

## 영역 보정: `toCropRect`

`react-easy-crop`이 주는 값은 소수점이고, 확대·이동 중 계산 오차로 원본 밖으로 살짝 나가기도 한다. 그래서 자르기 전에 **원본 안에 들어가는 정수 정사각형**으로 맞추는 함수를 따로 만들었다.

```ts
export function toCropRect(area: CropArea, imageWidth: number, imageHeight: number): CropRect {
  const maxSize = Math.max(1, Math.floor(Math.min(imageWidth, imageHeight)));
  const size = Math.min(maxSize, Math.max(1, Math.round(Math.min(area.width, area.height))));
  const clamp = (value: number, limit: number) =>
    Math.min(Math.max(0, Math.round(value)), Math.max(0, Math.floor(limit) - size));
  return { x: clamp(area.x, imageWidth), y: clamp(area.y, imageHeight), size };
}
```

하는 일은 네 가지다.

1. 가로세로가 조금 다르면 **짧은 쪽**을 한 변으로 쓴다.
2. 한 변이 원본의 짧은 변보다 커지지 않게 막는다.
3. 너무 작아도 최소 1px은 남긴다.
4. 시작 좌표가 음수면 0으로, 오른쪽·아래로 넘치면 안쪽으로 당긴다.

## Canvas로 자르기: `cropToBlob`

```ts
export async function cropToBlob(imageSrc: string, area: CropArea, outputSize = 512): Promise<Blob> {
  const image = await loadImage(imageSrc);
  const rect = toCropRect(area, image.naturalWidth, image.naturalHeight);

  const canvas = document.createElement('canvas');
  canvas.width = outputSize;
  canvas.height = outputSize;
  const context = canvas.getContext('2d');
  if (!context) throw new Error('사진을 자르지 못했어요.');

  context.fillStyle = '#ffffff';            // 투명 PNG 대비 흰 배경
  context.fillRect(0, 0, outputSize, outputSize);
  context.imageSmoothingQuality = 'high';
  context.drawImage(image, rect.x, rect.y, rect.size, rect.size, 0, 0, outputSize, outputSize);

  return new Promise((resolve, reject) => {
    canvas.toBlob((blob) => (blob ? resolve(blob) : reject(new Error('사진을 자르지 못했어요.'))),
      'image/jpeg', 0.9);
  });
}
```

`drawImage`의 인자 9개짜리 형태가 핵심이다. 앞 4개(`rect.x, rect.y, rect.size, rect.size`)는 **원본에서 잘라낼 영역**, 뒤 4개(`0, 0, 512, 512`)는 **캔버스에 그릴 위치와 크기**다. 자르기와 축소가 한 번에 된다.

원본 크기는 `naturalWidth`/`naturalHeight`로 읽었다. `width`/`height`는 화면에 표시된 크기라 원본 좌표와 맞지 않는다.

## 업로드 흐름 바꾸기

`Account` 화면에서는 파일을 고르면 바로 올리던 코드를 팝업을 여는 코드로 바꿨다.

```ts
const changePhoto = (file: File | undefined) => {
  if (fileRef.current) fileRef.current.value = '';   // 같은 파일을 다시 골라도 onChange가 오게
  if (!file) return;
  const invalid = validateProfileImage(file);
  if (invalid) { setProfileError(invalid); return; }
  setCropSrc(URL.createObjectURL(file));               // 브라우저 안 임시 주소로 팝업에 띄움
};

const uploadCropped = async (area: CropArea) => {
  if (!cropSrc) return;
  setPhotoBusy(true);
  try {
    const blob = await cropToBlob(cropSrc, area);
    updateMe(await updateProfileImage(blob));
    closeCrop();
    showToast('프로필 사진을 바꿨어요.');
  } catch (err) {
    setCropError(getErrorMessage(err, '사진을 올리지 못했어요.'));  // 팝업은 열어 둔 채 다시 시도
  } finally {
    setPhotoBusy(false);
  }
};
```

신경 쓴 부분:

- **`URL.revokeObjectURL`**: `createObjectURL`로 만든 주소는 직접 풀어줘야 메모리가 돌아온다. 팝업을 닫을 때 해제한다.
- **실패하면 팝업을 닫지 않는다**: 다시 영역을 고르지 않고 바로 재시도할 수 있게 오류를 팝업 안에 띄운다.
- API 함수는 `File` 대신 `Blob`을 받게 바꿨다. `FormData`에 Blob을 넣을 땐 파일 이름을 줘야 해서 `'profile.jpg'`를 붙였다. 서버는 이름이 아니라 내용으로 형식을 판별한다.

```ts
form.append('image', file, file instanceof File ? file.name : 'profile.jpg');
```

## 테스트: `node:test` + Vite

Canvas 부분은 브라우저가 필요하지만 `toCropRect`는 순수 함수라 바로 테스트할 수 있다. 별도 테스트 프레임워크를 들이지 않고 Node 내장 `node:test`를 썼다. TypeScript 파일은 Vite의 `ssrLoadModule`로 불러왔다.

```js
import assert from 'node:assert/strict';
import { after, test } from 'node:test';
import { createServer } from 'vite';

const server = await createServer({ /* middlewareMode, hmr 끔 등 */ });
after(() => server.close());
const { toCropRect, PROFILE_OUTPUT_SIZE } = await server.ssrLoadModule('/src/lib/cropImage.ts');

test('an uneven area becomes a square using the shorter side', () => {
  assert.deepEqual(toCropRect({ x: 0, y: 0, width: 400, height: 380 }, 1000, 800),
    { x: 0, y: 0, size: 380 });
});

test('an area that slips past the right or bottom edge is pulled back inside', () => {
  assert.deepEqual(toCropRect({ x: 950, y: 790, width: 100, height: 100 }, 1000, 800),
    { x: 900, y: 700, size: 100 });
});
```

테스트는 모두 7개로, 위의 네 가지 보정 규칙(반올림, 짧은 변, 경계 밖, 최소 1px)과 출력 크기 512px을 하나씩 확인한다. 경계 처리는 눈으로 확인하기 어려워서 테스트로 먼저 고정해 두니 마음이 편했다.

## 정리

- 좌표 보정(`toCropRect`)과 그리기(`cropToBlob`)를 나누니 보정 로직만 따로 테스트할 수 있었다.
- `drawImage` 9개 인자로 자르기와 축소를 한 번에 했다.
- Object URL 해제, 실패 시 팝업 유지 같은 작은 것들이 사용성을 꽤 바꾼다.

코드: [MockData-Capstone/Frontend](https://github.com/MockData-Capstone/Frontend) `src/lib/cropImage.ts`, `tests/profile-crop.test.mjs`
