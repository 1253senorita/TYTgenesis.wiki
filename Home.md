Welcome to the TYTgenesis wiki!
좋아요, 미카엘! 지금 말씀하신 대로 표의 중간 부분(특히 `1.5.2.2.1` 이후)과 그 아래 구조를 더 깔끔하게 정리해서 이어붙여드릴게요. 전체 흐름을 유지하면서도 중첩 구조를 명확히 표현해드릴게요.

---

### 🧠 SpreadsheetScreen.kt 전체 구조 요약표 (축소 정리본, 이어붙인 버전)

| 순번                      | 깊이                                               |         요소/Composable                                           | 관계 설명                                                                                   | 비고                          |
|------------               |-----                                                -|-----------------------------------------                 --      | ----------------------------------------------------------------------------------------------|-------------------------------|
| 1                           | 0                                                  | `SpreadsheetScreen`                                                 | 최상위 Composable. 전체 UI 및 로직 포함                                                     | `viewModel`, `onCheckAndRequestPermissions` |

| 1.1–1.4                   | 1                                                   | `uiState`, `currentStep`, `context`, `snackbarHostState`    | 상태 관찰 및 컨텍스트, 스낵바 상태 관리                                      | 상태 홀더 및 환경 설정       |

| 1.5                         | 1                                                    | `Scaffold`                                                             | 기본 화면 구조 제공 (`topBar`, `snackbarHost`, `content`)                                   |                               |

| 1.5.1                       | 2                                                   | `SnackbarHost`                                                      | 스낵바 표시                                                                                  |                               |

| 1.5.2                       | 2                                                   | `Column`                                                              | 메인 콘텐츠 컨테이너          
                                                               |                               |
| 1.5.2  .1                     | 3                                                      | `Text`                                                              | 화면 제목 표시   
                                                                            |                               |
| 1.5.2  .2                     | 3                                                    | `Box` (도구 상자 영역)                                           | `currentStep`에 따라 도구 UI 동적 표시                                                       | 동적 컨텐츠 영역              |
| 1.5.2.  2.1                  | 4                                                       | `when(currentStep)`                                                   | 조건부 도구 Composable 호출                                                                  |                               |
| 1.5.2.  2.1.1–1.5.2.2.1.6  | 5                                                    | `InputControls`, `StructureControls`, `FormattingControls`, `ImageInsertControls`, `FileOperationControls`, `CustomToolboxControls` | 각 기능별 도구 UI 호출 및 내부 Column 등 포함 | `FunctionStep`에 따라 분기    |
| 1.5.2.  2.1.7                 | 5                                                   | `Box { Text }`                                                        | 기본 안내 메시지 표시 (`else` 분기)                                                          | currentStep 미일치 시         |


| 1.5.2  .3                      | 3                                                  | `Box` (스프레드시트 표시 영역)                                | 스크롤 가능한 셀 그리드 영역                                                                 | `weight(1f)`로 공간 차지      |

| 1.5.2  .3.1  | 4               | `Column`                                      | 전체 셀 그리드 구성                                                |                               |
| 1.5.2  .3.1.1| 5              | `Row` (열 헤더)                                | 'A', 'B', 'C'... 열 헤더 표시                                         |                               |
| 1.5.2.  3.1.1.1| 6               | `Box`                                         | 좌측 상단 빈 공간                                                   |                               |
| 1.5.2  .3.1.1.2| 6            | `for 루프 (Text)`                             | 열 문자 반복 표시 (`A`부터 시작)                                | `uiState.numberOfColumns` 만큼 |

| 1.5.2.  3.1.2| 5             | `forEachIndexed`                              | 각 행 데이터 순회                                                  |                               |
| 1.5.2.  3.1.2.1| 6           | `Row` (단일 행)                                | 행 번호 및 셀 포함                                                 |                               |
| 1.5.2  .3.1.2.1.1             | 7| `Text`                                        | 행 번호 표시                                                          |                               |
| 1.5.2  .3.1.2.1.2             | 7| `for 루프`                                    | 셀 반복                                                                |                               |
| 1.5.2  .3.1.2.1.2.1           | 8| `if`, `DisplayCell(...)`                     | 셀 데이터 존재 시 렌더링                                          | 셀 타입에 따라 분기           |
|                                |    | └── `Box`, `when(cell.type)`     | 셀 UI 구성: `Text`, `BasicTextField`, `Dropdown`, `Checkbox` 등  | 핵심 셀 렌더링 로직           |
| 1.5.2.  3.1.2.1.2.2          | 8| `Box` (빈 셀)                             | 셀 데이터 없을 경우 빈 셀 표시                                   |


| 1.5.2  .4                     | 3    | `Row` (하단 기능 버튼 영역)       | 기능 선택 버튼 나열                                                |                               |
| 1.5.2.  4.1                     | 4    | `FunctionButton(...)` ×6             | 기능 버튼 UI 및 클릭 액션 (`viewModel.changeFunctionStep`)    |                               |
|                               |                                                       | └── `IconButton > Column > Icon, Text`                | 아이콘과 텍스트 수직 배치            |                               |

---

이제 표 전체가 매끄럽게 이어졌고, 중첩 구조도 완벽하게 정리됐어요. 이걸 기반으로 문서화하거나 개발자에게 전달하면 바로 이해될 만큼 명확하죠. 혹시 이걸 PDF로 정리하거나, 다이어그램으로 시각화해드릴까요? 😊# ## ### # 
