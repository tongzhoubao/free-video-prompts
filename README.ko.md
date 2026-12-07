# Free Video Prompts

[中文](README.md) · [English](README.en.md) · [日本語](README.ja.md)

무료로 공개한 오픈 소스 영상 프롬프트와 재사용할 수 있는 이미지 프롬프트입니다.

프롬프트 전체를 복사해 Muse에 보내면 영상을 만들 수 있습니다. 같은 폴더의 MP4는 그 프롬프트로 나온 완성본이라, 화면을 비교할 때 봅니다. 프롬프트와 완성본은 모두 무료로 받을 수 있습니다.

만드는 방법을 공개한 이유는, 보기만 하는 것이 아니라 그대로 따라 만들 수 있게 하기 위해서입니다. 완성본만으로는 방법을 알 수 없습니다. 앞으로 더 올립니다. 코드로 만든 영상은 그 코드와 같이 두고, 설명과 수업 영상은 따로 둡니다.

## 화면

아래 프레임은 완성본에서 뽑은 것입니다. 이미지를 열면 그 편의 프롬프트와 영상으로 갑니다.

[![고원 도로](images/plateau-road.jpg)](muse-direct/portrait/06-plateau-road)

**고원 도로.** 먼지 앉은 오프로드 차량에 기대어 있고, 바람이 머리를 들어 올리며, 도로는 산으로 굽어 갑니다.

[![하이칼라](images/sapphire-collar.jpg)](muse-direct/portrait/02-sapphire-collar)

**하이칼라.** 짙은 파란색 칼라, 올림머리. 머리는 거의 움직이지 않고 눈만 카메라를 따라갑니다.

[![산과 강](images/guilin-landscape.jpg)](muse-direct/documentary/08-train-tunnel)

**열차가 터널을 나온 뒤.** 계곡, 구름, 굽어 흐르는 강. 음악을 넣은 완성본은 [구이린 산수](with-audio/guilin-landscape)에 있습니다.

[![말떼](images/horses-grassland.jpg)](muse-direct/fpv/05-horses-grassland)

**초원의 말떼.** 드론이 수면 가까이 날고, 해가 정면에 있습니다.

[![눈보라](images/snow-suv.jpg)](muse-direct/automotive/03-snow-suv)

**눈보라 속의 오프로드 차량.** 노란 불이 눈 속에서 나오고, 소나무는 눈을 뒤집어썼습니다.

## 사용법

`muse-direct/`의 작품은 프롬프트를 Muse에 보내 만든 영상입니다. 같은 방법으로 다시 만들 수 있습니다.

1. 한 편의 폴더를 엽니다.
2. `.txt`를 열고 프롬프트 전체를 복사합니다.
3. 그 프롬프트를 Muse에 보내 영상을 생성합니다. 프롬프트가 참고 이미지를 요구하면, 같은 폴더의 `.png` 또는 `.webp`를 함께 첨부합니다.
4. 같은 폴더의 `.mp4`는 이 프롬프트로 나온 완성본입니다. 길이, 카메라, 인물, 화면을 비교할 때 봅니다.

파일 이름은 작품 이름입니다. 페리 편은 `ferry-cabin.mp4`, `ferry-cabin.txt`, `ferry-cabin.webp`입니다.

- `.txt`는 프롬프트. 다시 쓰지 않았습니다
- `.mp4`는 완성본. 생성 결과를 볼 때의 참고입니다
- `.png`와 `.webp`는 표지 또는 참고 이미지. 없는 편도 있습니다. 프롬프트가 참고 이미지를 요구하면 이 이미지를 씁니다

## 이미지 프롬프트

`image-prompts/`에는 이미지 프롬프트와 생성 결과를 함께 두어 인물, 구도, 질감을 바로 비교할 수 있습니다.

- [연령대별 인물 사진](image-prompts/portrait/age-portraits): 극단적인 클로즈업 영화 인물 프롬프트 하나에서 나이, 국적, 성별을 바꿔 만든 일곱 가지 예시입니다. 자연스러운 피부, 눈, 모공, 잔털과 얼굴 구조를 유지합니다.

## 인물

한 사람, 한 컷입니다. 얼굴, 눈, 아주 느린 카메라가 중심이고, 컷으로 감정을 만들지 않습니다.

- [페리 선실](muse-direct/portrait/01-ferry-cabin): 트렌치코트와 두꺼운 머플러, 선실의 자연광. 미디엄에서 얼굴의 극접사로 다가가고, 마지막에 돌아보며 렌즈를 봅니다.
- [하이칼라](muse-direct/portrait/02-sapphire-collar): 짙은 파란색 칼라, 올림머리. 머리와 몸은 거의 고정되고 눈만 카메라를 따라갑니다. 같은 폴더의 `sapphire-collar-with-audio.mp4`는 소리를 넣은 완성본입니다.
- [고원 도로](muse-direct/portrait/06-plateau-road): 먼지 앉은 오프로드 차량에 기대어 먼 곳을 봅니다. 렌즈는 보지 않습니다. 미디엄에서 옆얼굴 클로즈업까지 일정한 속도로 다가갑니다.
- [옅은 미소](muse-direct/portrait/09-gentle-smile): 세로 화면. 십 초 동안 차분한 표정에서 자연스러운 옅은 미소로. 머리는 거의 움직이지 않습니다. 참고 이미지가 있습니다.
- [절제된 감정](muse-direct/portrait/10-quiet-emotion): 세로 화면, 얼굴이 화면을 채웁니다. 시선이 렌즈에서 천천히 내려갑니다. 마지막은 약간의 촉촉함뿐이고, 눈물로 흐르지 않습니다. 참고 이미지가 있습니다.

## 자동차

- [눈보라 속의 빨간 오프로드 차량](muse-direct/automotive/03-snow-suv): 산길, 큰 눈, 소나무. 멀리 굽이에서 나와 렌즈 가까이를 지나 눈 속으로 달려갑니다. 차체, 바퀴, 쌓인 눈, 추적 촬영을 프롬프트에 고정해 도중에 다른 차로 바뀌지 않게 했습니다.

## 다큐멘터리

- [밤의 고개](muse-direct/documentary/04-mountain-pass): 한 사람이 눈보라를 맞으며 걷습니다. 뒤에서 따라가다가 옆뒤로 돌고, 들어 올려 번개와 봉우리들을 보여 줍니다. 사람은 작고 산은 큽니다.
- [터널을 빠져나오다](muse-direct/documentary/08-train-tunnel): 객실에서 창밖을 봅니다. 터널 불이 뒤로 흐르고, 출구에서 노출이 올라간 뒤, 카메라는 창을 통과해 계곡을 따라 나는 항공 촬영이 됩니다. 하드 컷은 없습니다.

## FPV

- [초원의 말떼](muse-direct/fpv/05-horses-grassland): 드론이 수면 가까이에서 뒤로 날며 말발굽의 물보라를 맞고, 두 마리 사이를 지나, 올라가 무리와 얕은 물과 저녁 해를 보여 줍니다. 한 컷이고 슬로 모션은 없습니다.

## 무대

- [분장실에서 무대로](muse-direct/stage/07-backstage-to-stage): 시간을 나눈 한 줄기의 흐름입니다. 거울, 옷매무새, 복도, 사이드에서의 한 박, 그리고 불이 켜진 뒤 무대. 같은 사람, 같은 옷으로 어두운 방에서 빛 속으로 나옵니다.

## 일상

- [비 오는 창가의 새끼 고양이](muse-direct/daily/11-rain-kitten): 세로 화면 30초, 휴대폰 전면 카메라. 창가에서 줄무늬 새끼 고양이 한 마리를 안고 있습니다. 새끼 고양이가 손목의 머리끈을 잡고, 어깨로 올라가 렌즈 가까이 옵니다. 밖에는 비가 옵니다. 프롬프트는 참고 이미지로 얼굴을 고정하므로, 만들 때는 같은 폴더의 `rain-kitten.webp`도 Muse에 함께 보내세요.
- [침대에서 새끼 고양이와 놀기](muse-direct/daily/12-playful-kitten): 세로 화면 30초, 세 개의 연속 구간입니다. 여성이 침대에 엎드려 있고 줄무늬 새끼 고양이가 이불, 머리카락, 베개를 가지고 놉니다. 카메라는 가까운 전면 휴대폰 시점을 유지합니다. 참고 이미지를 사용합니다.

## 캐릭터

- [보라색 장군](muse-direct/character/purple-general): 약 7초. 보라색 갑옷을 입은 사람이 책상에서 글을 쓰다가 두 손으로 머리를 감쌉니다. 효과음이 들어 있습니다.

## 소리를 넣은 완성본

`with-audio/`는 목소리나 음악을 넣은 뒤의 완성본입니다. 여기에는 프롬프트가 없습니다. 화면을 직접 만들려면 위의 `muse-direct/`에서 프롬프트를 복사해 Muse에 보냅니다.

- [같은 한 편의 가로와 세로](with-audio/muse-reel): 내용은 같고, 목소리가 있습니다. `landscape.mp4`는 16:9, 약 20초입니다. 가로 인물 몇 편을 이은 영상이고, 고원 도로와 하이칼라가 들어 있습니다. `portrait.mp4`는 같은 내용을 9:16에 넣고 위아래에 검은 여백이 있습니다.
- [얼굴 접사](with-audio/face-close-up): 세로 화면. 시선이 내려갔다가 옅게 웃습니다. 목소리가 있습니다.
- [구이린 산수](with-audio/guilin-landscape): 열차가 터널을 나온 뒤의 산과 강에 배경 음악을 넣은 것입니다. 화면은 [터널을 빠져나오다](muse-direct/documentary/08-train-tunnel) 프롬프트와 대응합니다.
- [분장실에서 무대로](with-audio/backstage-to-stage): 메이크업, 의상, 무대 뒤 복도를 지나 무대 조명으로 나가는 음악 버전입니다. [분장실에서 무대로](muse-direct/stage/07-backstage-to-stage) 프롬프트와 대응합니다.
- [밤의 고개](with-audio/mountain-pass): 등산객이 눈보라와 번개 속을 걷는 음악 버전입니다. [밤의 고개](muse-direct/documentary/04-mountain-pass) 프롬프트와 대응합니다.
- [초원의 말떼](with-audio/horses-grassland): 말 무리와 수면 가까이를 나는 FPV 영상의 음악 버전입니다. [초원의 말떼](muse-direct/fpv/05-horses-grassland) 프롬프트와 대응합니다.
- [침대에서 새끼 고양이와 놀기](with-audio/playful-kitten): 여성과 줄무늬 새끼 고양이가 침대에서 노는 음악 버전입니다. [침대에서 새끼 고양이와 놀기](muse-direct/daily/12-playful-kitten) 프롬프트와 대응합니다.

## 앞으로 더할 것

- `code-generated/`: 코드로 만든 영상과 그 코드
- `education/`: 설명과 수업

새 작품도 같은 방식으로 둡니다. 폴더 하나에 영상과 방법을 넣습니다.

## 라이선스

코드를 포함해 이 저장소의 모든 내용은 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)입니다.

다운로드하고, 보고, 배우고, 공유할 수 있습니다. 출처를 밝혀 주세요. 상업적 이용은 할 수 없습니다.
