<div align="center">

# fract-ol

**MiniLibX로 망델브로 집합, 쥘리아 집합, Burning Ship 프랙탈을 그리고 확대·이동·색 변경을 지원하는 그래픽 프로그램**

![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![42Seoul](https://img.shields.io/badge/42Seoul-Circle_2-000000?style=flat-square)
![score](https://img.shields.io/badge/score-125%25_(bonus)-2EA043?style=flat-square)
![MiniLibX](https://img.shields.io/badge/MiniLibX-macOS-000000?style=flat-square&logo=apple&logoColor=white)

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a04fa35c86e0162ba1294caddbfdf684c1cf9d25/out/fract_ol/img/b-mandelbrot.png" width="32%" alt="Mandelbrot"> <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a04fa35c86e0162ba1294caddbfdf684c1cf9d25/out/fract_ol/img/b-julia-2.png" width="32%" alt="Julia"> <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a04fa35c86e0162ba1294caddbfdf684c1cf9d25/out/fract_ol/img/b-burning.png" width="32%" alt="Burning Ship">

</div>

> 42서울 2서클 그래픽 과제입니다. 과제 소개는 [블로그 글](https://duckgi.tistory.com/13)에도 정리했습니다.

## 과제 소개

화면의 픽셀마다 복소평면의 점을 대응시키고, 그 점에서 점화식을 반복했을 때 얼마나 빨리 발산하는지에 따라 색을 칠해 프랙탈을 그리는 과제입니다. 42에서 제공하는 그래픽 라이브러리 MiniLibX로 창을 띄우고 키보드·마우스 입력을 처리합니다.

## 지원하는 프랙탈

| 이름 | 점화식 | 실행 |
|:--|:--|:--|
| Mandelbrot | z₀ = c, zₙ₊₁ = zₙ² + c (c는 픽셀 좌표) | `./fractol Mandelbrot` |
| Julia | z₀ = 픽셀 좌표, zₙ₊₁ = zₙ² + c (c는 인자로 받음) | `./fractol Julia -0.4 0.6` |
| Burning Ship (보너스) | 허수부를 계산할 때 실수부·허수부 곱의 절댓값을 씀 | `./fractol Burning_ship` |

## 구현

- **좌표 변환.** 1000×1000 창의 각 픽셀을, 현재 화면 중심(`scope_x`, `scope_y`)과 보이는 폭(`range`, 처음 4.0)을 기준으로 복소평면 좌표로 바꿉니다.
- **발산 판정.** 최대 500번 반복하면서 |z|²이 4를 넘으면 멈추고, 남은 반복 횟수를 색 값으로 씁니다. 끝까지 발산하지 않은 점은 0(검은색)입니다.
- **이미지 버퍼.** 픽셀을 창에 하나씩 찍지 않고 `mlx_new_image`로 만든 이미지 버퍼에 먼저 모두 그린 뒤, `mlx_put_image_to_window`로 한 번에 출력해 렌더링 속도를 높였습니다.
- **커서 중심 확대.** 휠을 굴리면 `range`를 0.5배 또는 2배로 바꾸고, 커서 위치가 화면에서 같은 자리에 남도록 중심 좌표를 함께 옮깁니다.
- **인자 검사.** 쥘리아 인자는 직접 만든 `atod`로 실수로 바꿉니다. 숫자와 점 이외의 문자, 점이 두 개 이상인 값, 정수부가 너무 큰 값은 오류 메시지를 출력하고 끝냅니다. 프랙탈 이름이나 인자 개수가 맞지 않으면 사용법을 안내합니다.

## 조작법

코드(`key_hook.c`, `mouse_hook.c`)에 들어 있는 값 그대로입니다.

| 입력 | 키코드 (macOS) | 동작 | 빌드 |
|:--|:--|:--|:--|
| 마우스 휠 (버튼 5) | 5 | 커서 위치를 중심으로 2배 확대 | 필수, 보너스 |
| 마우스 휠 (버튼 4) | 4 | 커서 위치를 중심으로 2배 축소 | 필수, 보너스 |
| `ESC` | 53 | 이미지와 창을 지우고 종료 | 필수, 보너스 |
| 창 닫기 버튼 | 이벤트 17 | 종료 | 필수, 보너스 |
| `←` `→` `↓` `↑` | 123 124 125 126 | 화면 이동 (보이는 폭의 10%씩) | 보너스 |
| `Q` `W` `E` `R` | 12 13 14 15 | 색 바꾸기 (반복 횟수를 5, 7, 10, 16비트 왼쪽으로 밀어 다른 색 채널로 보냄) | 보너스 |

## 실행 가이드

처음 받아서 실행하는 순서대로 적었습니다. 터미널 화면은 GitHub Actions의 macOS 러너(macOS 26, Apple clang 21)에서 실제로 실행한 결과입니다.

### 준비물

| 항목 | 내용 |
|:--|:--|
| 운영체제 | macOS (Makefile이 `-framework OpenGL -framework AppKit`으로 링크) |
| 컴파일러 | Xcode Command Line Tools. 없으면 `xcode-select --install` |
| 그래픽 라이브러리 | MiniLibX (macOS용 `minilibx_opengl`). 42 클러스터 맥에는 이미 깔려 있으니 2단계를 건너뜁니다 |

설치가 됐는지는 이렇게 확인합니다.

```bash
cc --version
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/fract_ol/00-env.png" width="720" alt="환경 확인">

### 1단계. 코드 받기

```bash
git clone https://github.com/duckgii/fract_ol.git
cd fract_ol
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/fract_ol/01-clone.png" width="720" alt="git clone">

### 2단계. MiniLibX 설치 (개인 맥만)

Makefile은 `-lmlx`로 링크하고 소스는 `#include <mlx.h>`를 씁니다. 그래서 `libmlx.a`와 `mlx.h`를 컴파일러가 기본으로 찾는 `/usr/local/lib`, `/usr/local/include`에 넣어 둡니다. 아래 저장소는 macOS용 MiniLibX(opengl 버전)를 그대로 올려 둔 공개 사본입니다.

```bash
cd ~
git clone https://github.com/Db1zz/minilibx_opengl.git
cd minilibx_opengl
make
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/fract_ol/02-mlx-clone.png" width="720" alt="MiniLibX 받기">

`make`를 하면 OpenGL이 deprecated라는 경고가 많이 나오지만 마지막에 `ranlib libmlx.a`가 보이면 성공입니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/fract_ol/03-mlx-make.png" width="720" alt="MiniLibX 빌드">

```bash
sudo mkdir -p /usr/local/lib /usr/local/include
sudo cp libmlx.a /usr/local/lib/
sudo cp mlx.h /usr/local/include/
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/fract_ol/04-mlx-install.png" width="720" alt="MiniLibX 설치">

### 3단계. 빌드

```bash
cd ~/fract_ol
make
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/fract_ol/05-make.png" width="720" alt="make 결과">

최신 Apple clang(21)에서는 `ft_atod.c`의 `len` 변수가 "값만 넣고 쓰지 않는 변수"로 잡혀 `-Werror` 때문에 멈춥니다. 과제를 제출하던 2024년 42 맥의 clang에서는 나지 않던 오류입니다. 코드를 고치지 않고 빌드하려면 `-Werror`만 빼서 다시 실행합니다.

```bash
make CFLAGS='-Wall -Wextra'
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/fract_ol/05b-make-cflags.png" width="720" alt="CFLAGS 바꿔 빌드">

실행 파일 `fractol`이 생겼는지 확인합니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/fract_ol/06-ls.png" width="720" alt="실행 파일 확인">

### 4단계. 잘못된 인자 넣어 보기

인자가 없거나, 프랙탈 이름과 인자 수가 맞지 않으면 사용법을 출력하고 바로 끝납니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/fract_ol/07-noarg.png" width="720" alt="인자 없음"><br>
<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/fract_ol/08-badargs.png" width="720" alt="인자 수 틀림">

쥘리아 인자는 그림을 그리면서 검사하기 때문에, 창이 잠깐 뜬 뒤 메시지를 출력하고 끝납니다. 정수부가 4 이상이면 `number is too big!!`, 숫자가 아니면 `it is not valid number!!`가 나옵니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/fract_ol/09-bignum.png" width="720" alt="너무 큰 수"><br>
<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/fract_ol/10-notnum.png" width="720" alt="숫자가 아님">

### 5단계. 망델브로 집합

```bash
./fractol Mandelbrot
```

1000×1000 창이 뜨고 아래 그림이 그려집니다. 왼쪽은 필수 빌드(`make`), 오른쪽은 보너스 빌드(`make bonus`)의 기본 색입니다. 필수는 반복 횟수×7을 그대로 색 값으로 쓰고, 보너스는 반복 횟수를 256으로 나눈 나머지를 4비트 밀어서 씁니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a04fa35c86e0162ba1294caddbfdf684c1cf9d25/out/fract_ol/img/m-mandelbrot.png" width="45%" alt="Mandelbrot 필수"> <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a04fa35c86e0162ba1294caddbfdf684c1cf9d25/out/fract_ol/img/b-mandelbrot.png" width="45%" alt="Mandelbrot 보너스">

### 6단계. 마우스 휠로 확대·축소

커서를 확대하고 싶은 곳(아래는 망델브로 집합의 "해마 골짜기", 창 좌표 314, 472)에 두고 휠을 굴립니다. 캡처에서는 휠 버튼 5(아래로 굴리기)를 보냈습니다. 한 칸마다 보이는 폭이 절반이 되고, 커서 아래 점은 제자리에 남습니다.

| 2칸 확대 (4배) | 6칸 확대 (64배) |
|:--:|:--:|
| <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a04fa35c86e0162ba1294caddbfdf684c1cf9d25/out/fract_ol/img/b-mandelbrot-zoom2.png" width="400"> | <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a04fa35c86e0162ba1294caddbfdf684c1cf9d25/out/fract_ol/img/b-mandelbrot-zoom6.png" width="400"> |

반대로 굴리면 다시 2배씩 멀어집니다. 아래는 필수 빌드에서 3칸 확대한 뒤 화면 가운데에서 3칸 축소한 모습입니다.

| 3칸 확대 | 다시 3칸 축소 |
|:--:|:--:|
| <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a04fa35c86e0162ba1294caddbfdf684c1cf9d25/out/fract_ol/img/m-mandelbrot-zoom3.png" width="400"> | <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a04fa35c86e0162ba1294caddbfdf684c1cf9d25/out/fract_ol/img/m-mandelbrot-zoomout.png" width="400"> |

### 7단계. 쥘리아 집합

`Julia` 뒤에 복소수 c의 실수부와 허수부를 넣습니다. 값에 따라 모양이 완전히 달라집니다.

```bash
./fractol Julia -0.4 0.6
./fractol Julia -0.8 0.156
./fractol Julia 0.285 0.01
./fractol Julia -0.70176 -0.3842
./fractol Julia 0 0.8
```

| `-0.4 0.6` (필수) | `-0.4 0.6` (보너스) | `-0.8 0.156` |
|:--:|:--:|:--:|
| <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a04fa35c86e0162ba1294caddbfdf684c1cf9d25/out/fract_ol/img/m-julia.png" width="260"> | <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a04fa35c86e0162ba1294caddbfdf684c1cf9d25/out/fract_ol/img/b-julia-1.png" width="260"> | <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a04fa35c86e0162ba1294caddbfdf684c1cf9d25/out/fract_ol/img/b-julia-2.png" width="260"> |
| **`0.285 0.01`** | **`-0.70176 -0.3842`** | **`0 0.8`** |
| <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a04fa35c86e0162ba1294caddbfdf684c1cf9d25/out/fract_ol/img/b-julia-3.png" width="260"> | <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a04fa35c86e0162ba1294caddbfdf684c1cf9d25/out/fract_ol/img/b-julia-4.png" width="260"> | <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a04fa35c86e0162ba1294caddbfdf684c1cf9d25/out/fract_ol/img/b-julia-5.png" width="260"> |

### 8단계. 보너스 빌드

```bash
make bonus CFLAGS='-Wall -Wextra'
```

보너스도 같은 `len` 경고가 있어서 최신 clang에서는 `CFLAGS`를 바꿔 빌드합니다. 실행 파일 이름은 똑같이 `fractol`입니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/fract_ol/11-bonus.png" width="720" alt="make bonus">

**Burning Ship**

```bash
./fractol Burning_ship
```

| 처음 화면 | 왼쪽 끝 꼬리(창 좌표 60, 497)에서 5칸 확대 (32배) |
|:--:|:--:|
| <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a04fa35c86e0162ba1294caddbfdf684c1cf9d25/out/fract_ol/img/b-burning.png" width="400"> | <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a04fa35c86e0162ba1294caddbfdf684c1cf9d25/out/fract_ol/img/b-burning-zoom5.png" width="400"> |

32배로 당겨 보면 꼬리를 따라 작은 배 모양이 줄지어 있는 것이 보입니다.

**방향키로 이동**

한 번 누를 때마다 보는 위치가 보이는 폭의 10%만큼 움직입니다. `←`를 누르면 보는 위치가 왼쪽으로 가므로 그림은 오른쪽으로 밀리고, `↓`를 누르면 그림이 위로 올라갑니다.

| `←` 3번 | 이어서 `↓` 2번 |
|:--:|:--:|
| <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a04fa35c86e0162ba1294caddbfdf684c1cf9d25/out/fract_ol/img/b-move-left3.png" width="400"> | <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a04fa35c86e0162ba1294caddbfdf684c1cf9d25/out/fract_ol/img/b-move-down2.png" width="400"> |

**색 바꾸기**

| `Q` | `W` | `E` | `R` |
|:--:|:--:|:--:|:--:|
| <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a04fa35c86e0162ba1294caddbfdf684c1cf9d25/out/fract_ol/img/b-color-q.png" width="190"> | <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a04fa35c86e0162ba1294caddbfdf684c1cf9d25/out/fract_ol/img/b-color-w.png" width="190"> | <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a04fa35c86e0162ba1294caddbfdf684c1cf9d25/out/fract_ol/img/b-color-e.png" width="190"> | <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a04fa35c86e0162ba1294caddbfdf684c1cf9d25/out/fract_ol/img/b-color-r.png" width="190"> |

`ESC`를 누르거나 창의 닫기 버튼을 누르면 프로그램이 끝납니다. CI에서 `ESC`를 보냈을 때 프로세스가 끝나는 것도 확인했습니다.

### 9단계. 정리

```bash
make fclean
```

오브젝트 파일, libft·ft_printf 라이브러리, 실행 파일을 모두 지웁니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/fract_ol/13-fclean.png" width="720" alt="make fclean">

### 자주 나는 문제

| 증상 | 원인과 해결 |
|:--|:--|
| `cp: /usr/local/lib: No such file or directory` | 새 맥에는 `/usr/local/lib`이 없을 수 있습니다. `sudo mkdir -p /usr/local/lib /usr/local/include` 후 다시 복사합니다. |
| `fatal error: 'mlx.h' file not found` | MiniLibX가 설치되지 않았습니다. 2단계를 먼저 합니다. |
| `variable 'len' set but not used [-Werror,...]` | 최신 clang의 경고가 `-Werror`로 오류가 된 것입니다. `make CFLAGS='-Wall -Wextra'`로 빌드합니다. |

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/fract_ol/t1-nolib.png" width="720" alt="문제 1"><br>
<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/fract_ol/t2-nomlx.png" width="720" alt="문제 2">

### 실행 화면은 어떻게 찍었나

- 터미널 화면은 GitHub Actions macOS 러너에서 위 명령을 그대로 실행한 출력입니다.
- macOS 러너의 화면은 1024×768이라 1000×1000 창이 잘립니다. 아래가 macOS 러너에서 실제로 뜬 창의 모습입니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/82d2e8a3f588cbcdbcf167f13486e258346d6842/out/fract_ol/mac/m-mandelbrot.png" width="600" alt="macOS 러너 화면">

- 그래서 프랙탈 창 화면은 GitHub Actions Ubuntu 러너의 가상 디스플레이(Xvfb)에서 찍었습니다. 저장소 코드는 그대로 두고, CI 안에서만 Linux용 MiniLibX([42Paris/minilibx-linux](https://github.com/42Paris/minilibx-linux))로 링크를 바꿔 빌드했습니다. 코드는 macOS 키코드(12~15, 53, 123~126)로 키를 구분하기 때문에, X11 키 값을 같은 macOS 키코드로 바꿔 주는 작은 라이브러리를 CI에서만 `LD_PRELOAD`로 끼워 키를 보냈습니다. 그리는 코드는 같아서 macOS에서도 같은 그림이 나옵니다.

## 동료 평가

평가 결과 125%(보너스 포함)를 받았고, 이런 코멘트를 받았습니다.

> "보너스까지 구현하셨으며 평가표에 나와있는 사항을 전부 만족해주셨습니다! … 정말 꼼꼼하게 구현하신게 보여서 outstanding 을 드릴 수 밖에 없었습니다."

## 파일 구조

```
.
├── mandatory/
│   ├── fractol.c          main, 인자 검사, 픽셀 순회
│   ├── calculate_type.c   Mandelbrot, Julia 반복 계산
│   ├── mouse_hook.c       휠 확대·축소
│   ├── key_hook.c         ESC 종료
│   ├── ft_atod.c          문자열을 실수로 변환, 입력 검사
│   └── fractol_utils.c    초기화, 픽셀 쓰기
├── bonus/                 Burning Ship, 방향키, 색 변경이 추가된 버전
├── libft/                 Libft
├── printf/                ft_printf
└── Makefile
```
