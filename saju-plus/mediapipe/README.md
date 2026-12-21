# 온디바이스 얼굴 분석 런타임 (0원 · 기기 브라우저 안에서만 실행)

- `vision_bundle.mjs` · `wasm/vision_wasm_internal.{js,wasm}` · `wasm/vision_wasm_nosimd_internal.{js,wasm}`
  — `@mediapipe/tasks-vision@0.10.21` (Google LLC, Apache-2.0). 브라우저에서 WASM으로 실행되며 서버 호출이 없다.
- `face_landmarker.task` — MediaPipe Face Landmarker float16 모델(3.76MB, Google LLC, Apache-2.0).
  478개 얼굴 랜드마크 + 52개 표정 blendshape. 사진은 이 런타임에 넘겨 분석한 뒤 즉시 메모리에서 비운다.

빌드·배포: `build/build_html.py`가 `build/face_lib.js`를 index.html에 인라인하고, 이 폴더는
`tools/prepare_deploy.py`가 `deploy/richmom-tools/saju-plus/mediapipe/`로 함께 복사한다.
index.html은 `./mediapipe/vision_bundle.mjs`를 동적으로 불러오며(지연 로드), 열 수 없으면 화면에
안내를 띄우고 '사진 없이 간이 관상 자가 체크'로 같은 규칙의 리포트를 제공한다.
