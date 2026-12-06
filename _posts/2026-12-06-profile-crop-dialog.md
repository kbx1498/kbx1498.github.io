---
title: "react-easy-crop으로 프로필 사진 자르기 팝업 만들기"
date: 2026-12-06 11:00:00 +0900
categories: [Frontend, React]
tags: [react, typescript, react-easy-crop, zipfit]
---

ZIPFIT의 내 정보 화면에서는 프로필 사진을 바꿀 수 있다. 원래는 파일을 고르는 즉시 서버로 올렸는데, 아바타가 원형으로 보이다 보니 얼굴이 가장자리에 있는 사진은 잘려 보였다. 그래서 **사진을 고르면 영역을 먼저 고르고, 그 부분만 올리도록** 바꿨다 (기능 ID AUTH-05).

이 글은 영역을 고르는 팝업 이야기고, 실제로 이미지를 자르는 부분은 [다음 글](/posts/profile-crop-canvas/)에서 다룬다.

## 라이브러리 선택: react-easy-crop

드래그로 위치를 옮기고, 휠이나 두 손가락으로 확대하는 기능을 직접 만들기엔 손이 많이 간다. `react-easy-crop`은

- 드래그, 휠, 핀치 줌을 기본으로 지원하고
- `aspect={1}`, `cropShape="round"`로 원형 정사각형 영역을 바로 쓸 수 있고
- 사용자가 고른 영역을 **원본 이미지 픽셀 좌표**로 알려준다.

마지막 항목이 중요했다. 화면에 보이는 크기가 아니라 원본 기준 좌표를 주니까 자르는 쪽에서 비율을 다시 계산할 필요가 없다.

```bash
npm install react-easy-crop
```

## 역할 나누기

팝업이 업로드까지 하면 재사용하기 어렵다. 그래서 역할을 이렇게 나눴다.

- **팝업 (`ProfileCropDialog`)**: 사진을 보여주고, 사용자가 고른 영역만 `onConfirm(area)`로 알려준다.
- **내 정보 화면 (`Account`)**: 받은 영역으로 이미지를 잘라 업로드하고, 성공하면 팝업을 닫는다.

```tsx
interface ProfileCropDialogProps {
  imageSrc: string | null;
  busy?: boolean;
  error?: string | null;
  onConfirm: (area: CropArea) => void;
  onClose: () => void;
}
```

## 핵심 코드

```tsx
const MIN_ZOOM = 1;
const MAX_ZOOM = 3;
const ZOOM_STEP = 0.25;

export default function ProfileCropDialog({ imageSrc, ...rest }: ProfileCropDialogProps) {
  if (!imageSrc) return null;
  // 다른 사진을 고르면 key가 바뀌어 위치·크기가 처음 상태로 돌아간다
  return <CropDialog key={imageSrc} imageSrc={imageSrc} {...rest} />;
}

function CropDialog({ imageSrc, busy = false, error, onConfirm, onClose }) {
  const [crop, setCrop] = useState<Point>({ x: 0, y: 0 });
  const [zoom, setZoom] = useState(MIN_ZOOM);
  const [area, setArea] = useState<Area | null>(null);

  return (
    <Dialog open title="프로필 사진 영역 선택" confirmLabel="적용하기"
      busy={busy} confirmDisabled={!area}
      onConfirm={() => { if (area) onConfirm(area); }} onClose={onClose}>
      <div className="profile-crop__stage">
        <Cropper
          image={imageSrc} crop={crop} zoom={zoom}
          minZoom={MIN_ZOOM} maxZoom={MAX_ZOOM}
          aspect={1} cropShape="round" showGrid={false}
          onCropChange={setCrop} onZoomChange={setZoom}
          onCropComplete={(_, pixels) => setArea(pixels)}
        />
      </div>
      {/* − 버튼, 확대 막대(range), + 버튼 */}
    </Dialog>
  );
}
```

### `key`로 상태 초기화하기

사진 A를 확대해 둔 상태에서 사진 B를 고르면, 확대 배율과 위치가 그대로 남는 문제가 있었다. `useEffect`로 `imageSrc`가 바뀔 때마다 상태를 되돌릴 수도 있지만, 바깥 컴포넌트에서 **`key={imageSrc}`**를 주면 React가 안쪽 컴포넌트를 새로 만들어서 상태가 자연스럽게 처음으로 돌아간다. 상태 초기화 코드가 따로 필요 없어서 이 방법을 썼다.

### 확대 막대와 버튼

휠이나 핀치를 모르는 사용자도 있어서 `−` / `+` 버튼과 `range` 막대를 같이 뒀다. 끝에 닿으면 버튼을 비활성화하고, 업로드 중(`busy`)에는 모두 막는다.

```tsx
<button type="button" aria-label="축소"
  disabled={busy || zoom <= MIN_ZOOM}
  onClick={() => setZoom((v) => Math.max(MIN_ZOOM, v - ZOOM_STEP))}>−</button>
```

## 스타일에서 신경 쓴 것

`react-easy-crop`은 부모 크기를 꽉 채운다. 부모에 크기를 안 주면 팝업이 화면 전체로 커지기 때문에, 정사각형 틀을 정해 뒀다.

```css
.profile-crop__stage {
  position: relative;
  width: min(100%, 300px);
  aspect-ratio: 1;
  overflow: hidden;
  touch-action: none; /* 모바일에서 드래그가 페이지 스크롤로 넘어가지 않게 */
}
```

원 바깥은 기본값이 검은 반투명인데, ZIPFIT은 밝은 화면이라 어색했다. `cropAreaStyle`의 `boxShadow`를 바탕색 계열로 바꿔 흐리게 덮었다.

```tsx
const CROP_AREA_STYLE = {
  border: '2px solid #ffffff',
  boxShadow: '0 0 0 9999em rgba(247, 247, 245, 0.78)',
};
```

## 정리

- 영역 선택은 라이브러리에 맡기고, 팝업은 **영역만 알려주는** 역할로 좁혔다.
- 사진이 바뀔 때 상태 초기화는 `key`로 해결했다.
- 다음 글에서는 받은 영역으로 Canvas에서 실제로 자르고, 그 계산을 테스트한 이야기를 쓴다.

코드: [MockData-Capstone/Frontend](https://github.com/MockData-Capstone/Frontend) `src/components/ProfileCropDialog`
