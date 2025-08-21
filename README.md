# TOOL-A와 TOOL-B의 Proteomics 데이터 분석 성능 비교 보고서

## 1. 개요
본 보고서는 동일한 Proteomics 데이터에 대해 서로 다른 분석 알고리즘을 사용하는 두 도구, TOOL-A와 TOOL-B의 성능을 정량적으로 비교하기 위해 작성되었음.
이러한 분석 도구는 Protein 및 Peptide 서열을 자동으로 분석하며, 분석 결과의 정확성, 민감도 및 포괄성은 후속 연구에서 중요한 선택 기준이 됨.

본 보고서에서는 다음 세 가지 데이터를 기반으로 두 분석 도구를 비교함:
- `FASTA.fasta`: 전체 단백질 서열 데이터
- `tool_A_results.tsv`: TOOL-A 분석 결과
- `tool_B_results.tsv`: TOOL-B 분석 결과

분석 도구의 성능은 다음 네 가지 기준을 통해 비교함:
- 고유 Peptide 수
- 고유 Protein 수
- Simplified-Semi-Tryptic (SST) 비율
- 평균 Protein Sequence Coverage

본 비교는 동일한 입력 데이터를 기준으로 두 도구의 탐지 범위와 해석 민감도를 측정하고, 생물학적 해석에 영향을 줄 수 있는 성능 차이를 평가하는 데 목적이 있음.
각 지표는 Python 기반 분석 코드와 시각화 도구를 활용하여 산출하였음.

---

## 2. 분석 환경
Python 3 기반 Jupyter Notebook(`proteomics_analysis.ipynb`)에서 전체 분석을 수행함.
주요 라이브러리는 다음과 같으며, 제출 파일 중 `requirements.txt`에서도 확인할 수 있음.
- Jupyter 1.1.1
- pandas 2.3.1
- matplotlib 3.10.3
- seaborn 0.13.2
- matplotlib-venn 1.1.2

---

## 3. 분석 결과

### 3.1 고유 Peptide 수

| Peptide 수 비교 (Bar plot) | Peptide 수 비교 (Venn Diagram) |
|---|---|
| <img src="img/peptide_counts_barplot.png" alt="Peptide Counts Bar Plot" width="400"> | <img src="img/peptide_counts_venn_diagram.png" alt="Peptide Counts Venn Diagram" width="400"> |

- **분석 결과**
    - TOOL-A: 53,158개
    - TOOL-B: 16,395개
- **해석**
    - TOOL-A는 TOOL-B에 비해 약 3.2배 많은 고유 Peptide를 식별하였고, 두 도구가 공통으로 식별한 Peptide는 전체 대비 약 18.7%로 상대적으로 적은 수준임. 이는 두 도구 간의 알고리즘 차이로 인해 탐지 대상에 상당한 차이가 발생했음을 시사함.

### 3.2 고유 Protein 수

| Protein 수 비교 (Bar plot) | Protein 수 비교 (Venn Diagram) |
|---|---|
| <img src="img/protein_counts_barplot.png" alt="Protein Counts Bar Plot" width="400"> | <img src="img/protein_counts_venn_diagram.png" alt="Protein Counts Venn Diagram" width="400"> |

- **분석 결과**
    - TOOL-A: 4,960개
    - TOOL-B: 2,491개
- **해석**
    - TOOL-A는 TOOL-B에 비해 약 2배 많은 고유 Protein을 탐지함. TOOL-B가 식별한 Protein의 약 97.4%는 TOOL-A도 포함하고 있었으며, 반대로 TOOL-A가 식별한 Protein의 약 51.0%는 TOOL-B에서 확인되지 않음. 이는 TOOL-A의 탐지 범위가 TOOL-B보다 더 넓음을 의미함.

### 3.3 Simplified-Semi-Tryptic Peptide 비율

| SST Peptide 비율 비교 (Barplot) |
|---|
| <img src="img/sst_ratios_barplot.png" alt="SST Ratios Bar Plot" width="400"> |

- **분석 결과**
    - TOOL-A: 31.68%
    - TOOL-B: 21.12%
- **해석**
    - TOOL-A의 SST Peptide 비율은 TOOL-B보다 약 1.5배 높게 나타났으며, 이는 TOOL-A가 보다 다양한 절단 패턴에 대해 높은 민감도로 비표준 Peptide까지 탐색할 수 있음을 나타냄.

### 3.4 평균 Protein Sequence Coverage

| Coverage 비율 비교 (Bar plot) | Coverage 비율 비교 (Box plot) |
|---|---|
| <img src="img/coverage_ratios_barplot.png" alt="Coverage Ratios Bar Plot" width="400"> | <img src="img/coverage_boxplot.png" alt="Coverage Box Plot" width="400"> |

- **분석 결과**
    - TOOL-A: 21.17%
    - TOOL-B: 16.27%
- **해석**
    - TOOL-A의 평균 Protein Sequence Coverage는 21.17%로 TOOL-B의 16.27%보다 약 5%p 높게 나타났으며, 중앙값과 3사분위값 역시 TOOL-A가 더 높은 값을 보여 전반적으로 더 높은 서열 탐지 성능을 시사함.
    - 특히, TOOL-A는 최대 Coverage가 96.67%로 TOOL-B의 80.49%보다 높아 일부 단백질에 대해 매우 포괄적인 서열 탐지가 이루어진 점이 주목됨.
    - 또한, TOOL-A의 표준편차가 0.18로 TOOL-B(0.13)보다 높아 더 넓은 범위의 Coverage 분포를 갖고 있어 다양한 탐지 깊이를 보였음을 알 수 있음.
    - 이러한 통계적 차이는 TOOL-A의 탐지 범위가 TOOL-B보다 넓고 다양한 특성을 가짐을 보여줌.

---

## 4. 결론

| Criteria | TOOL-A | TOOL-B |
|---|---|---|
| **고유 Peptide 수** | 53158 | 16395 |
| **고유 Protein 수** | 4960 | 2491 |
| **SST 비율** | 31.68% | 21.12% |
| **평균 Protein sequence coverage** | 21.17% | 16.27% |

- 네 가지 평가 지표(고유 Peptide 수, 고유 Protein 수, SST 비율, 평균 Coverage) 모두에서 TOOL-A가 TOOL-B보다 뛰어난 성능을 나타냄.
- TOOL-A는 TOOL-B에 비해 약 3.2배 더 많은 고유 Peptide와 약 2배 가까운 고유 Protein을 탐지하였으며, SST 비율과 평균 Protein Sequence Coverage에서도 우위를 보임.
- 이 결과는 TOOL-A가 더 넓은 탐색 범위와 높은 민감도, 그리고 더 깊은 서열 Coverage를 제공함을 뒷받침함.

따라서, 본 분석 대상 데이터와 평가 기준에 근거할 때 TOOL-A가 더 우수한 분석 도구로 판단되며, 활용 우선순위가 높다고 결론 지음.

---

## 5. 첨부
- 분석 코드: `proteomics_analysis.ipynb`
- 의존성 목록: `requirements.txt`
- 원본 보고서: `Proteomics_Tool_Comparison_Report.pdf`

---

## 데이터 (Data)

본 분석에 사용된 원본 데이터 파일(`FASTA.fasta`, `tool_A_results.tsv`, `tool_B_results.tsv`)은 데이터 소유권 문제로 인해 이 저장소에 포함되어 있지 않습니다.

분석 코드를 실행하려면, 프로젝트 루트 디렉토리에 `data/` 폴더를 생성하고 아래 형식에 맞는 파일들을 위치시켜야 합니다.

-   **`FASTA.fasta`**: 인간 단백질 서열 정보가 담긴 FASTA 형식의 파일입니다.
-   **`tool_A_results.tsv`**: A 분석 도구의 결과로, 'ProteinName'과 'PeptideSequence' 등의 컬럼을 포함하는 TSV(탭으로 구분된) 파일입니다.
-   **`tool_B_results.tsv`**: B 분석 도구의 결과로, 'ProteinName'과 'PeptideSequence' 등의 컬럼을 포함하는 TSV 파일입니다.
