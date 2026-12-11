<p align="center">
  <picture>
    <img src="app.png" width="120" alt="Code Highlighter">
  </picture>
</p>

<h1 align="center">Code Highlighter</h1>
<p align="center">문서용 코드 하이라이터 · v1.0.0</p>

<p align="center">
  <picture><img src="hwp.png" width="50" alt="한글"></picture> &nbsp;
  <picture><img src="word.png" width="50" alt="Word"></picture> &nbsp;
  <picture><img src="powerpoint.png" width="50" alt="PowerPoint"></picture>
</p>

한글, Word, PowerPoint에서 코드의 구문에 따라 글자색을 적용하는 Windows용 도구입니다. 문서에 입력된 코드를 선택하면 내용을 바꾸지 않고 구문별 색상을 적용할 수 있습니다.

## 다운로드

- 버전: **v1.0.0**
- 플랫폼: Windows x64
- 배포 파일: [`Code-Highlighter-v1.0.0-Windows-x64.zip`](https://github.com/JSeong2024/oneul/releases/download/code-highlighter-v1.0.0/Code-Highlighter-v1.0.0-Windows-x64.zip)

[GitHub Releases](https://github.com/JSeong2024/oneul/releases)에서 배포 파일을 공개합니다.

ZIP 전체를 압축 해제한 후 `Code-Highlighter.exe`를 실행합니다. Python을 별도로 설치할 필요는 없습니다. `_internal` 폴더는 실행 파일과 함께 유지합니다.

## 주요 기능

- 11개 언어 지원 및 자동 감지
- 선택 영역 및 현재 셀 강조
- 최초 강조 시 문서 작업 허용, 이후 즉시 적용
- 사용자 정의 색상 테마 및 코드 미리보기
- 실행 취소·다시 실행 및 문서별 세션 복구본
- 오로라 도크, 접기·펼치기 및 측면 툴팁
- 한국어·영어 인터페이스

## 지원 편집기

<table align="center">
  <thead>
    <tr>
      <th>편집기</th>
      <th>파일 형식</th>
      <th>선택 영역</th>
      <th>현재 셀</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>한글</td>
      <td align="center">HWP / HWPX</td>
      <td align="center">지원</td>
      <td align="center">지원</td>
    </tr>
    <tr>
      <td>Microsoft Word</td>
      <td align="center">DOC / DOCX</td>
      <td align="center">지원</td>
      <td align="center">지원</td>
    </tr>
    <tr>
      <td>Microsoft PowerPoint</td>
      <td align="center">PPT / PPTX</td>
      <td align="center">지원</td>
      <td align="center">—</td>
    </tr>
  </tbody>
</table>

각 편집기의 Windows 데스크톱 버전이 설치되어 있어야 합니다. PowerPoint는 독립된 텍스트 상자 또는 도형 내부의 선택 텍스트를 지원하며, 표 셀과 그룹 도형은 제외합니다.

## 사용 방법

<p align="center">
  <picture>
    <img width="80%" alt="image" src="https://github.com/user-attachments/assets/cdd13079-b940-473e-a093-fa3beb8f4018" />
  </picture>
</p>

1. Code Highlighter를 실행하고 저장된 문서를 엽니다.
2. 강조할 코드 영역을 직접 드래그하여 선택하거나, 해당 코드가 들어 있는 한글·Word 표의 셀 안에 커서를 두세요.
3. 도크에서 강조 버튼을 누르거나 단축키를 사용합니다.
4. 처음 사용하는 문서는 **허용 및 강조**를 선택합니다.

프로그램이 실행되는 동안에는 한 번 허용한 문서를 다시 확인하지 않습니다. 문서 등록 및 해제는 [설정 → 문서 관리] 에서 변경할 수 있습니다.

<table align="center">
  <thead>
    <tr>
      <th>기본 단축키</th>
      <th>기능</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>H</kbd></td>
      <td>선택 영역 강조</td>
    </tr>
    <tr>
      <td align="center"><kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>J</kbd></td>
      <td>현재 셀 강조</td>
    </tr>
    <tr>
      <td align="center"><kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>R</kbd></td>
      <td>색상 초기화</td>
    </tr>
    <tr>
      <td align="center"><kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>U</kbd></td>
      <td>도크 접기·펼치기</td>
    </tr>
  </tbody>
</table>

지원 편집기와 선택 상태에 따라 강조 아이콘이 활성화됩니다. 도크는 화면 가장자리로 이동할 수 있습니다.

## 도크 인터페이스

### 기본 작업

<p><picture><img src="dock/collapse.png" width="32" align="middle" alt=""></picture>&nbsp;<strong>도크 접기</strong> — 도크를 접어 작은 버튼만 표시합니다.</p>

<p><picture><img src="dock/expand.png" width="32" align="middle" alt=""></picture>&nbsp;<strong>도크 펼치기</strong> — 접힌 도크를 다시 펼칩니다.</p>

<p><picture><img src="dock/status.png" width="32" align="middle" alt=""></picture>&nbsp;<strong>작업 상태</strong> — 현재 문서 및 작업 상태를 표시하며, 클릭하면 작업 보고서를 엽니다.</p>

<p><picture><img src="dock/highlight-cell.png" width="32" align="middle" alt=""></picture>&nbsp;<strong>현재 셀 강조</strong> — 한글·Word 표의 현재 셀에 구문별 색상을 적용합니다.</p>

<p><picture><img src="dock/highlight-selection.png" width="32" align="middle" alt=""></picture>&nbsp;<strong>선택 영역 강조</strong> — 선택한 코드에 구문별 색상을 적용합니다.</p>

<p><picture><img src="dock/undo.png" width="32" align="middle" alt=""></picture>&nbsp;<strong>실행 취소</strong> — 이전 강조 작업을 취소합니다.</p>

<p><picture><img src="dock/redo.png" width="32" align="middle" alt=""></picture>&nbsp;<strong>다시 실행</strong> — 취소한 작업을 다시 적용합니다.</p>

작업 상태 아이콘은 문서의 등록 여부, 편집기 연결 상태 및 작업 결과 등에 따라 달라집니다.

### 사용자 설정

<p><picture><img src="dock/palette.png" width="32" align="middle" alt=""></picture>&nbsp;<strong>언어 및 테마</strong> — 프로그래밍 언어와 색상 테마를 선택합니다.</p>

<p><picture><img src="dock/settings.png" width="32" align="middle" alt=""></picture>&nbsp;<strong>설정</strong> — 색상 테마, 단축키, 인터페이스 및 등록 문서 등을 관리합니다.</p>

<p><picture><img src="dock/more.png" width="32" align="middle" alt=""></picture>&nbsp;<strong>더보기</strong> — 추가 기능을 표시하거나 숨깁니다.</p>

### 추가 기능

더보기 버튼을 눌러 다음 기능을 사용할 수 있습니다.

<p><picture><img src="dock/reset.png" width="32" align="middle" alt=""></picture>&nbsp;<strong>색상 초기화</strong> — 대상 코드에 적용된 색상을 초기화합니다.</p>

<p><picture><img src="dock/diagnostics.png" width="32" align="middle" alt=""></picture>&nbsp;<strong>편집기 연결 진단</strong> — 문서 편집기의 연결 상태를 점검합니다.</p>

<p><picture><img src="dock/documents.png" width="32" align="middle" alt=""></picture>&nbsp;<strong>등록 문서 관리</strong> — 작업을 허용할 문서를 등록하거나 등록을 해제합니다.</p>

<p><picture><img src="dock/report.png" width="32" align="middle" alt=""></picture>&nbsp;<strong>최근 작업 보고서</strong> — 최근 작업 결과 및 오류를 확인합니다.</p>

<p><picture><img src="dock/exit.png" width="32" align="middle" alt=""></picture>&nbsp;<strong>프로그램 종료</strong> — Code Highlighter를 종료합니다.</p>

## 지원 언어

Python, C, C++, C#, Java, JavaScript, HTML, CSS, Verilog, SystemVerilog, VHDL

팔레트 메뉴에서 자동 감지 또는 수동 선택을 할 수 있습니다. 자동 감지가 모호하면 마지막 수동 선택 언어를 사용합니다. 한 선택 영역에는 하나의 언어를 적용합니다.

## 색상 테마

<table align="center">
  <thead>
    <tr>
      <th>구분</th>
      <th>색상</th>
      <th>HEX</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>키워드</td>
      <td align="center"><picture><img src="colors/B44578.svg" width="64" alt="#B44578"></picture></td>
      <td align="center"><code>#B44578</code></td>
    </tr>
    <tr>
      <td>함수 및 메서드</td>
      <td align="center"><picture><img src="colors/7040B0.svg" width="64" alt="#7040B0"></picture></td>
      <td align="center"><code>#7040B0</code></td>
    </tr>
    <tr>
      <td>숫자 및 연산자</td>
      <td align="center"><picture><img src="colors/315D91.svg" width="64" alt="#315D91"></picture></td>
      <td align="center"><code>#315D91</code></td>
    </tr>
    <tr>
      <td>문자열</td>
      <td align="center"><picture><img src="colors/0A3069.svg" width="64" alt="#0A3069"></picture></td>
      <td align="center"><code>#0A3069</code></td>
    </tr>
    <tr>
      <td>클래스</td>
      <td align="center"><picture><img src="colors/953800.svg" width="64" alt="#953800"></picture></td>
      <td align="center"><code>#953800</code></td>
    </tr>
    <tr>
      <td>특수 값</td>
      <td align="center"><picture><img src="colors/315D91.svg" width="64" alt="#315D91"></picture></td>
      <td align="center"><code>#315D91</code></td>
    </tr>
    <tr>
      <td>변수 및 구분 기호</td>
      <td align="center"><picture><img src="colors/000000.svg" width="64" alt="#000000"></picture></td>
      <td align="center"><code>#000000</code></td>
    </tr>
    <tr>
      <td>주석</td>
      <td align="center"><picture><img src="colors/57606A.svg" width="64" alt="#57606A"></picture></td>
      <td align="center"><code>#57606A</code></td>
    </tr>
  </tbody>
</table>

색상 테마를 사용자 지정하거나 가져오기 및 내보내기할 수 있습니다.

## 문서 보호

- 저장된 로컬 문서만 작업할 수 있습니다.
- 문서별 최초 작업 전에 마지막 저장 상태의 복구본을 확보합니다.
- 대상 문서 및 선택 영역의 텍스트와 서식을 적용 전후에 검증합니다.
- 문서를 자동 저장하지 않습니다. 저장하지 않은 편집 내용 전체는 복구본에 포함되지 않습니다.
- 선택 범위는 최대 1,200자이며 일부 복합 개체 및 특수 문자·색상은 제한됩니다.

중요한 문서는 복사본으로 먼저 확인하고 작업 중에는 프로그램을 강제로 종료하지 마십시오.

## 문의 및 오류 제보

오류가 발생하면 더보기 → 최근 작업 보고서 → 결과 복사를 이용하십시오. 시작 오류는 `data/startup-error.log`에 기록됩니다.

[GitHub Issues](https://github.com/JSeong2024/oneul/issues)

---

<p align="center"><sub>© 2026 ONEUL</sub></p>
