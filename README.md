# 이순신 한자학습 XR — PNG 경량화 버전

**열두 척의 기적, 한문으로 만나다 · 체험형 학습관**

한자 원문, 독음, 뜻풀이, 글자별 설명과 확인 문제를 제공하는 역사 교육용 웹 콘텐츠입니다. 함선과 장군은 투명 PNG, 바다와 포격 효과는 Three.js로 표현합니다.

- 공개 사이트: https://imm-content.github.io/admiral-yi-hanja-xr/
- 저장소: https://github.com/imm-content/admiral-yi-hanja-xr

## 다섯 막

| 막 | 한자 원문 | 연출 |
|---|---|---|
| 1막 · 희망의 열두 척 | 今臣戰船 尙有十二 | 판옥선 12척 순차 등장 |
| 2막 · 죽을힘을 다하여 | 出死力 拒戰則猶可爲也 | 장군이 포함된 대장선 확대·전진 |
| 3막 · 필사의 각오 | 必死則生 必生則死 | 대장선과 장군의 결의 |
| 4막 · 울돌목의 물살 | 一夫當逕 足懼千夫 | 함선 없이 기존 바다와 섬 확대, 파도 계수 2.2 |
| 5막 · 명량해전 | 鳴梁海戰 | 판옥선 3척, 일본 전함 4척, 포격·화염·연기·침몰 |

5막은 내레이션 도중 빗나가는 포격을 하고 각 문장 종료 시 한 척씩 명중·침몰합니다. 1~3막은 남성, 4~5막은 여성 한국어 TTS를 우선 선택합니다. 실제 음색은 기기의 설치 음성에 따라 다릅니다.

## 파일 구성

```text
admiral-yi-hanja-xr/
├── index.html
├── README.md
└── assets/
    ├── japanese_warship.png
    ├── panokship01.png  # 장군이 갑판에 서 있는 대장선
    ├── panokship02.png
    ├── panokship03.png
    ├── panokship04.png
    ├── panokship05.png
    ├── panokship06.png
    ├── panokship07.png
    ├── panokship08.png
    ├── panokship09.png
    ├── panokship10.png
    ├── panokship11.png
    └── panokship12.png
```

PNG는 배경이 투명해야 합니다. panokship01.png는 장군이 갑판에 서 있는 합성 대장선 이미지입니다. 별도의 admiral-yi-sunsin.png는 호출하지 않습니다. 일본 전함 PNG 한 장을 네 개의 독립 스프라이트에 공유합니다. 기존 GLB 파일은 보관해도 되며 이 버전에서는 요청하지 않습니다.

## 경량화

- 선택한 막에 필요한 PNG만 요청하며 판옥선은 최대 3개씩 로딩합니다. 준비 완료 후 체험을 시작합니다.
- 이미 불러온 텍스처는 재사용합니다. 스마트폰에서는 긴 변 512픽셀, PC에서는 1024픽셀로 텍스처를 제한합니다. 원본 다운로드 용량 자체는 업로드한 PNG 크기에 따릅니다.
- 스마트폰 바다 격자는 80×80, PC는 160×160으로 줄이고 스마트폰 렌더링 픽셀 비율과 입자 수를 제한합니다. 바다 크기 8×8은 유지합니다.
- 함선은 카메라를 향하는 2D 이미지이므로 실제 3D 측면·후면 회전은 제공하지 않습니다.

## 배포

1. 기존 index.html과 README.md를 백업합니다.
2. 위 PNG 13개를 assets 폴더에 업로드합니다. 파일명 대소문자를 일치시킵니다.
3. 새 index.html을 테스트용 test9.html로 먼저 올린 후 PC와 스마트폰에서 확인합니다.
4. 확인 후 index.html과 README.md를 교체합니다.

Three.js CDN과 기존 울돌목 바다 이미지(https://imm-content.github.io/admiral-yi-battle-xr/uldolmok-sea-texture.png)를 사용하므로 인터넷 연결이 필요합니다. 역사적 장면은 교육용 재구성이며 실제 전투의 정밀 복원이 아닙니다. 이미지의 이용 권한을 확인하십시오.

개발 기술: HTML · CSS · JavaScript · Three.js · Web Speech API · Web Audio API · GitHub Pages
