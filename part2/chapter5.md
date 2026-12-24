# Chapter 5. 단일 세포 기술의 등장

2015년 5월, 하버드 의과대학의 Evan Macosko와 동료들은 마우스의 retina(망막)를 낱개 세포로 풀어 가느다란 관 속으로 흘려보낸 실험을 Cell에 발표했다. Retina는 여러 종류의 뉴런이 층을 이루어 정교하게 이어진 조직이다. 효소로 조직을 풀어 세포를 하나씩 떼어 놓으면 어느 세포가 어느 층에서 누구와 이어져 있었는지는 사라진다. 뉴런의 연결을 연구하는 신경과학자에게는 중요한 정보를 버리는 일이었다. Macosko와 동료들은 이렇게 풀어놓은 세포 44,808개의 유전자 발현을 하나하나 측정하고 발현이 비슷한 세포끼리 묶어 39개의 세포 집단으로 나누었다. 이 연구에서 개발한 Drop-seq는 한 번의 실험으로 세포 수천 개를 읽을 수 있게 한 최초의 기술 중 하나였다.

Drop-seq 이전에도 세포를 하나씩 담아 시퀀싱하는 방법이 있었다. 2009년에는 마우스 초기 배아에서 떼어 낸 세포 하나(blastomere, 할구)의 transcriptome(전사체)을 측정하는 데 성공했고(Tang et al., 2009) 이어진 몇 년 동안 Smart-seq, Smart-seq2 같은 plate(작은 칸이 늘어선 실험용 판) 기반 방법들이 등장했다. Smart-seq2는 Picelli et al.이 2013년에 발표한 방법이다. Fluorescence-activated cell sorting(형광 활성화 세포 분류, FACS)으로 알약 통의 칸마다 알약을 하나씩 넣듯이 세포를 plate의 well(칸)마다 하나씩 나누어 담은 다음 reverse transcriptase(역전사효소)로 각 세포의 mRNA를 cDNA로 바꾸고 증폭해서 시퀀싱한다. Smart-seq2는 reverse transcription(역전사)과 증폭의 조건을 다듬어 이전 방법보다 감도를 높였고 transcript(유전자에서 전사된 RNA)의 전체 길이에 걸쳐 정보를 얻기 때문에 alternative splicing(대체 스플라이싱)을 분석하는 데 유리했다. 하지만 plate 기반 방법은 한 번에 처리할 수 있는 세포의 수가 수백 개, 자동화 장비를 써도 수천 개에 그쳤다. 뇌 한 조각에 들어 있는 수십만 개의 세포를 이 방법으로 분류하려면 시간과 비용이 너무 많이 들었다.

# Droplet과 cell barcode

Drop-seq는 머리카락 굵기의 관 안에서 액체의 흐름을 정밀하게 제어하는 기술인 microfluidics(미세유체역학)를 이용한다. 손톱만 한 칩에 새긴 가는 채널에서 세 가지 흐름이 만난다(그림 5-1a). 첫 번째 흐름은 cell suspension(세포 현탁액)이고 두 번째 흐름은 barcode(바코드)가 붙은 microbead(미세 구슬, 이하 bead)가 떠 있는 lysis buffer(세포를 녹이는 용해액)다. 세 번째 흐름은 oil이다. 세 흐름이 합류하는 접합점에서 oil이 수용액 줄기를 끊어 droplet(기름 속의 작은 물방울)을 만든다. 각 droplet의 부피는 약 1나노리터, 지름은 약 0.1밀리미터이고 1분에 10만 개 이상이 생성된다. 세포와 bead를 묽게 흘려보내기 때문에 대부분의 droplet은 비어 있거나 둘 중 하나만 담고 세포 하나와 bead 하나를 함께 담은 일부만 데이터가 된다. 이렇게 묽게 넣어야 한 droplet에 세포 두 개가 들어가는 일을 줄일 수 있다.

Droplet 안에서 세포가 녹으면 세포의 mRNA가 풀려나오고 bead 표면의 oligo(dT) primer(프라이머)가 mRNA의 poly(A) 꼬리에 붙는다(그림 5-1b). 이 primer에는 증폭에 쓰는 서열(PCR handle) 말고도 세포와 분자를 구분하는 DNA 서열 두 가지가 더 들어 있다(그림 5-1c). 하나는 cell barcode(세포 바코드)다. Drop-seq에서는 한 bead에 달린 primer가 모두 같은 12염기 barcode를 가지고 다른 bead는 다른 barcode를 가진다. 시험지에 적힌 수험 번호로 누구의 답안인지 찾듯이, 시퀀싱 결과에서 cell barcode를 보면 어떤 cDNA가 어떤 세포에서 왔는지 알 수 있다. 다른 하나는 unique molecular identifier(고유 분자 식별자, UMI)다. 같은 bead에 달린 primer라도 8염기 UMI는 서로 다르기 때문에 mRNA 분자마다 다른 표지가 붙는다. 시퀀싱 전에는 cDNA를 PCR로 증폭하므로 분자 하나가 여러 번 읽힌다. Cell barcode, 유전자, UMI가 모두 같은 read(시퀀서가 읽은 짧은 DNA 서열)를 분자 하나로 세면 이 중복이 사라진다(그림 5-1e).

![그림 5-1. Droplet barcoding](../assets/figures/chapter5_figure1.png)

**그림 5-1. Droplet barcoding.** (a) Cell suspension과 lysis buffer에 뜬 bead가 나란히 흐르다가 oil을 만나 droplet이 된다. 세포와 bead를 함께 담은 droplet(이중 테두리)은 실제로는 그림보다 훨씬 드물다. (b) 세포가 녹으면 mRNA의 poly(A) 꼬리(점선)가 bead의 primer에 붙는다. Bead의 색은 서로 다른 cell barcode를 뜻한다. (c) Drop-seq primer의 구조. Cell barcode는 한 bead 안에서 모두 같고 UMI는 primer마다 다르다. A와 T가 이어지는 부분은 여덟 글자로 줄였다. (d) Drop-seq는 droplet을 깨고 bead를 모은 뒤 reverse transcription을 하고 10x Chromium은 gel bead(겔 비드)가 녹은 droplet 안에서 reverse transcription을 한다. (e) Cell barcode(색), UMI, 유전자가 모두 같은 read는 분자 하나로 센다. 패널 e의 서열과 유전자는 가상의 예이고 UMI는 네 글자로 줄였다. (Macosko et al. 2015의 Figure 1, 2와 Zheng et al. 2017의 Figure 1을 바탕으로 다시 그림)

Reverse transcription을 어디에서 하는지는 방법마다 다르다(그림 5-1d). Drop-seq는 mRNA가 bead에 붙은 뒤 droplet을 깨고 모은 bead를 튜브 하나에 넣어 한꺼번에 반응시킨다. Klein et al.이 Cell의 같은 호에 발표한 inDrop은 hydrogel bead에 달린 primer를 droplet 안에서 빛으로 떼어 내고 reverse transcription도 droplet 안에서 한다. 단일 세포 시퀀싱이 여러 연구실로 퍼지는 데에는 2016년에 나온 10x Genomics의 Chromium이 큰 몫을 했다. Chromium은 Drop-seq처럼 droplet을 이용하지만 gel bead가 droplet 안에서 녹아 primer를 풀어놓고 reverse transcription도 그 안에서 일어난다. 이 droplet을 GEM(Gel Bead in Emulsion)이라고 부른다. Zheng et al.(2017)에 따르면 gel bead는 droplet의 약 80%에 하나씩 들어가고 장비에 넣은 세포의 약 절반이 데이터로 남는다. 상업적 키트와 자동화 장비로 제공되었기 때문에 전문적인 microfluidics 기술이 없는 일반 연구실에서도 쉽게 쓸 수 있었다.

| 플랫폼 | 원리 | 한 번에 처리 가능한 세포 수 | Transcript coverage | 주요 장점 |
|--------|------|------------------------|--------------|----------|
| Smart-seq2 | Plate 기반 (FACS) | 수백~수천 | Full-length(전체 길이) | Alternative splicing 분석 가능, 높은 감도 |
| Drop-seq | Droplet 기반 (bead 표면 primer) | 수천~수만 | 3' 말단 | 대규모 처리 가능, 저비용(발표 당시 세포당 약 6.5센트) |
| 10x Genomics Chromium | Droplet 기반 (녹는 gel bead) | 시료당 수천~수만, 한 번에 최대 8개 시료 | 3' 또는 5' 말단 | 상업 키트와 자동화 장비 |

Drop-seq든 10x Chromium이든 단일 세포 RNA 시퀀싱(single-cell RNA sequencing, scRNA-seq)에는 cell membrane(세포막)이 온전한 세포가 필요하다. Cell membrane이 파괴되어 mRNA가 유출되면 어느 세포의 mRNA인지 알 수 없다. 그런데 연구에 쓰는 인간 뇌 조직은 대부분 postmortem tissue(사후 조직)다. 살아 있는 인간 뇌 조직은 뇌전증 수술 같은 특수한 경우가 아니면 얻기 어렵다. 냉동 보존된 postmortem tissue는 냉동과 해동 과정에서 cell membrane이 손상되어 온전한 세포를 분리하기가 어렵다. 이런 조직에는 핵만 꺼내 그 안의 RNA를 읽는 단일 핵 RNA 시퀀싱(single-nucleus RNA sequencing, snRNA-seq)을 쓴다.

# 단일 핵 RNA 시퀀싱

Cell membrane은 취약하지만 nuclear envelope(핵막)는 훨씬 견고하다. 그래서 냉동 조직을 갈아 세포를 부수어도 핵은 상당히 잘 보존된다(그림 5-2a). 조직에서 핵을 분리할 때는 fluorescence-activated nuclei sorting(형광 활성화 핵 분류, FANS)이나 centrifugation(원심분리)을 쓰고 분리한 핵은 10x Chromium 같은 플랫폼에 넣는다. 핵 안의 RNA는 세포 전체의 RNA보다 양이 적다. Plate 기반 방법(SMART-Seq v4)으로 읽은 마우스 visual cortex(시각 피질) 5층의 핵 463개를 짝이 되는 세포와 비교한 연구(Bakken et al., 2018)에서, exon(엑손)에 놓인 read만 셀 때 검출된 유전자 수의 중앙값은 세포가 약 9,500개, 핵이 약 5,000개였다(그림 5-2d). 핵에는 아직 splicing(스플라이싱)이 끝나지 않아 intron(인트론)이 남은 pre-mRNA(미성숙 mRNA)도 많다(그림 5-2b). 마우스 배양 세포로 잰 값(Habib et al., 2017)을 보면 intron에 놓인 read가 세포에서는 9.1%, 핵에서는 41.8%였다(그림 5-2c). 그래서 핵 데이터에서는 intron에 놓인 read까지 함께 세는 경우가 많다. Bakken et al.(2018)의 마우스 visual cortex 자료에서도 intron에 놓인 read를 더하면 검출된 유전자 수가 핵에서는 약 7,000개, 세포에서는 약 11,000개로 늘었다.

![그림 5-2. 신선 조직의 scRNA-seq와 냉동 조직의 snRNA-seq](../assets/figures/chapter5_figure2.png)

**그림 5-2. 신선 조직의 scRNA-seq와 냉동 조직의 snRNA-seq.** (a) 신선 조직은 효소로 풀어 온전한 세포를 얻고 냉동 조직은 갈아서 핵을 얻는다. Cytoplasm(세포질)에는 성숙한 mRNA가, 핵에는 intron이 남은 pre-mRNA가 많다. (b) 한 유전자 위에 놓인 read의 가상의 예. 핵에서는 intron에 놓인 read가 많다. (c) 유전체에서 위치를 찾은 read의 구성(마우스 3T3 세포와 핵, Habib et al. 2017의 Supplementary Figure 2e). (d) 검출된 유전자 수의 중앙값(마우스 visual cortex 5층의 핵 463개와 짝지은 세포, SMART-Seq v4, Bakken et al. 2018). (패널 c와 d는 두 논문의 본문과 보충 자료의 값으로 다시 그림)

핵에 있는 적은 양의 RNA만으로도 세포 유형을 구분할 수 있다는 것은 여러 연구에서 확인되었다. 같은 마우스 visual cortex 자료에서 intron에 놓인 read까지 세었을 때 세포와 핵은 똑같이 11개의 cluster(군집)로 나뉘었다. 핵을 쓰는 방법은 brain bank(뇌 은행)에 보관된 냉동 조직에도 적용할 수 있다. 3.5~5.5년 동안 보관된 사람의 postmortem hippocampus(해마)와 prefrontal cortex(전전두 피질)에서 얻은 핵 14,963개로도 알려진 세포 유형을 가려낼 수 있었다(Habib et al., 2017). 다만 사람의 microglia(미세아교세포)가 활성화될 때 늘어나는 유전자 일부는 핵에서 잘 잡히지 않는다(Thrupp et al., 2020). BICCN(BRAIN Initiative Cell Census Network)의 성인 뇌 아틀라스는 냉동 조직을 쓸 수 있다는 장점 때문에 대부분 snRNA-seq로 만들어졌다. 신선한 조직을 얻을 수 있었던 태아 뇌 아틀라스(Braun et al.)는 온전한 세포를 읽는 scRNA-seq로 만들어졌다.

Droplet을 쓰든 plate를 쓰든, 핵을 읽든 세포를 읽든 시퀀서에서 나오는 결과는 수많은 read다. 먼저 각 read가 reference genome(참조 유전체)의 어느 자리에서 왔는지 찾는 alignment(정렬)를 하여 어떤 유전자의 read인지 확인한다. 그다음 각 세포에서 각 유전자가 얼마나 검출되었는지를 나타내는 count matrix(세포-유전자 행렬)를 만든다(그림 5-3a). Droplet 기반 데이터에서는 cell barcode로 세포를 구분하고 UMI로 mRNA 분자의 수를 센다. Count matrix는 세포가 행이고 유전자가 열인 거대한 표여서 10만 개의 세포와 3만 개의 유전자를 분석하면 10만 곱하기 3만 크기의 표가 생긴다. 이 과정을 처리하는 대표적인 소프트웨어는 10x Genomics가 제공하는 Cell Ranger이고 STARsolo나 Alevin 같은 도구도 쓴다. 이 단계까지는 비교적 표준화되어 있지만 그다음부터는 선택지가 많아진다.

# 발현 데이터의 분석 단계

Count matrix를 만들면 먼저 quality control(품질 관리, QC)을 한다. 각 세포(또는 핵)에서 검출된 유전자의 수, 총 UMI의 수, mitochondrial gene(미토콘드리아 유전자)에서 온 UMI의 비율 등을 살펴보고 죽은 세포나 파괴된 핵, 혹은 두 세포가 하나의 droplet에 들어간 doublet을 제거한다(그림 5-3b). 혈액의 특정 효소 수치로 간세포의 손상을 알아내듯이 mitochondrial gene의 비율이 높으면 세포가 스트레스를 받았거나 cytoplasm이 유출되었다고 본다. QC 기준은 조직마다 다르게 설정해야 한다. 사람 조직 44개를 조사한 연구(Osorio and Cai, 2021)에서는 mitochondrial gene 비율 5%라는 흔한 기준이 13개 조직에 맞지 않았고 이런 조직에 같은 기준을 그대로 쓰면 건강한 세포까지 걸러질 수 있다.

<iframe src="../assets/animations/droplet-doublet.html?v=2" title="세포를 진하게 넣을 때 doublet이 생기는 과정" loading="lazy" style="display:block;width:100%;height:583px;margin:1.5em 0 1em;border:0">

![세포를 진하게 넣을 때 doublet이 생기는 과정](../assets/animations/droplet-doublet.png)

</iframe>

위 애니메이션은 세포를 묽게 넣을 때와 진하게 넣을 때를 견준 모의 데이터다. 한 droplet에 들어간 두 세포의 mRNA는 같은 bead에 붙으므로 count matrix에서는 세포 하나로 읽힌다. 그래서 excitatory neuron(흥분성 뉴런)의 [*SLC17A7*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=SLC17A7)과 inhibitory neuron(억제성 뉴런)의 [*GAD1*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=GAD1)이 한 줄에 함께 나타난다. 같은 종류의 세포 두 개가 섞이면 이런 표시가 나타나지 않는다. 사람 세포와 마우스 세포를 섞은 Drop-seq 실험에서는 세포 농도를 1마이크로리터당 12.5개에서 100개로 높이자 doublet의 추정 비율이 0.36%에서 11.3%로 늘었다(Macosko et al., 2015).

QC를 통과한 데이터는 세포마다 capture efficiency(포획 효율)가 달라서 생기는 기술적 차이를 줄이기 위해 normalization(정규화)을 거친다. 각 세포의 count를 총 count로 나눈 후 로그 변환하는 방법이 가장 흔하고 SCTransform 같은 통계 모델 기반 방법도 사용된다.

Normalization을 거친 데이터는 유전자 수만 개를 축으로 하는 고차원 공간에 있으므로 시각화하고 분석하려면 dimensionality reduction(차원 축소)이 필요하다. 먼저 principal component analysis(주성분 분석, PCA)로 데이터의 분산을 가장 잘 설명하는 principal component(주성분, PC)를 추출하고 보통 상위 20~50개의 PC를 다음 단계에 사용한다. PCA는 수만 개의 유전자 발현 값을 더 적은 수의 주요 패턴으로 요약한다. 예를 들어 여러 유전자의 발현이 동시에 올라가는 패턴이 하나의 PC가 될 수 있다. PCA는 선형 방법이고 UMAP(Uniform Manifold Approximation and Projection, 균일 다양체 근사 및 투영)은 고차원 공간에서의 데이터 구조를 2차원 또는 3차원 공간에 나타내는 비선형 방법이다. 수만 개의 유전자 정보를 가진 세포 하나가 2차원 지도 위의 점 하나가 된다. 단일 세포 논문에 흔히 등장하는 알록달록한 UMAP 그림이 이 과정의 결과물이다(그림 5-3d). UMAP에서 서로 가까이 모여 있는 세포들은 유전자 발현 패턴이 유사하다. UMAP은 가까운 이웃 관계를 살리도록 설계되었고 cluster 사이의 거리까지 보존한다고 보장하지는 않으므로 멀리 떨어진 두 무리가 얼마나 다른지는 지도 위의 거리로 판단할 수 없다.

유사한 세포들을 그룹으로 묶는 단계를 clustering(군집화)이라고 한다. 널리 사용되는 방법은 graph 기반의 Louvain 알고리즘과 Leiden 알고리즘이다. 이 방법들을 쓰려면 먼저 PCA 공간에서 각 세포를 graph의 node(점)로 놓고 비슷한 세포들 사이를 edge(선)로 연결해 k-nearest neighbor(k-최근접 이웃, kNN) graph를 만든다(그림 5-3c). 그다음 이 graph에서 edge가 밀집된 community(서로 많이 이어진 무리)를 찾아 cluster로 정의한다(그림 5-3d). 학생 수천 명을 좋아하는 과목이 비슷한 사람끼리 이어 놓고 서로 많이 이어진 학생들을 한 그룹으로 묶는 것과 같다. Louvain 알고리즘은 서로 이어지지 않은 세포들을 한 cluster로 묶는 경우가 있는데 이를 고친 Leiden 알고리즘(Traag et al., 2019)은 cluster 안의 세포들이 모두 이어지도록 보장한다. Cluster를 찾은 뒤에는 각 cluster에서 다른 cluster보다 높이 발현되는 marker gene(마커 유전자)을 찾아 세포 유형 이름을 붙이며 이 작업을 annotation(주석화)이라고 한다(그림 5-3e, f). 어떤 cluster가 어떤 세포 유형에 해당하는지는 연구자가 기존의 지식과 marker gene 정보를 종합하여 결정해야 하므로 annotation은 아직도 상당 부분 연구자의 판단에 의존한다.

![그림 5-3. Count matrix에서 세포 유형까지](../assets/figures/chapter5_figure3.png)

**그림 5-3. Count matrix에서 세포 유형까지.** 가상의 예로 만든 세포 762개를 실제 분석 도구로 처리한 결과다. (a) 세포와 유전자마다 UMI를 센 matrix의 일부. (b) QC. UMI가 적거나 mitochondrial gene 비율이 높은 손상된 세포(검은 사각형)와 UMI가 지나치게 많은 doublet 후보(흰 삼각형)를 뺀다. UMI 수만으로 doublet을 모두 찾아내지는 못한다. (c) Normalization과 PCA를 거친 뒤 비슷한 세포끼리 이은 kNN graph. 세포 110개를 PC 1과 PC 2의 평면에만 나타내어 다섯 무리가 모두 갈라져 보이지는 않는다. (d) Leiden 알고리즘으로 찾은 cluster를 나타낸 UMAP. 아직 이름이 없다. (e) Cluster마다의 marker gene 발현. 원의 크기는 그 유전자가 검출된 세포의 비율, 색은 평균 발현이다. (f) Marker gene으로 이름을 붙인 세포 유형.

Clustering은 세포들을 채취한 시점의 상태에 따라 분류한다. 세포들이 어떤 순서로 분화하는지는 trajectory analysis(궤적 분석), 혹은 pseudotime(의사시간) 분석으로 추론한다. 발달 중인 조직에서 한 시점에 세포들을 채취하면 어떤 세포는 미분화된 progenitor(전구세포)이고 어떤 세포는 부분적으로 분화된 중간 상태이며 어떤 세포는 완전히 분화된 성숙 세포일 것이다. 이 세포들을 유전자 발현 유사도에 따라 하나의 trajectory 위에 배열하면 분화의 순서와 각 분화 단계에서 어떤 유전자가 켜지고 꺼지는지를 추론할 수 있다. 씨앗, 새싹, 나무를 한자리에 모아 놓고 성장 과정을 추론하는 것과 비슷하다. Pseudotime이라는 이름은 분화 진행 정도를 나타내는 가상의 시간 축을 만들기 때문에 붙었다. Monocle이 이 분야의 선구적인 도구였고 유전자 발현의 다양성으로 분화 정도를 재는 CytoTRACE, 세포가 각 cell fate(세포 운명)에 이를 확률을 계산하는 Palantir, RNA velocity(RNA 속도)를 이용하는 scVelo 등이 뒤를 이었다. RNA velocity란 pre-mRNA와 성숙 mRNA의 비율을 이용하여 각 세포가 어떤 방향으로 변할지를 예측하는 방법이다. 발현이 일정할 때 성숙 mRNA의 양에서 기대되는 만큼보다 pre-mRNA가 많으면 그 유전자의 발현이 늘어나는 중이고 적으면 줄어드는 중이라고 본다. 이 방법들에는 저마다 한계가 있고 같은 데이터에 서로 다른 방법을 적용하면 상충되는 결과가 나오는 경우도 드물지 않다.

단일 세포 기술이 성숙하면서 여러 실험실, 여러 플랫폼, 여러 기증자에서 얻은 데이터를 하나로 통합하려는 연구자가 많아졌다. 이런 데이터에는 실험마다 생기는 기술적 차이인 batch effect(배치 효과)가 섞여 있다. 같은 세포라도 시약 로트(lot)가 다르거나 세포를 잡는 효율이 조금 다르거나 온도가 조금 다른 날 실험하면 데이터가 한쪽으로 치우친다. 서로 다른 실험실에서 수행된 두 실험의 데이터를 단순히 합치면 같은 세포 유형이더라도 다른 집단처럼 분리되어 보인다(그림 5-4b~d). 서울의 주민들을 찍은 사진과 부산의 주민들을 찍은 사진을 분석할 때, 카메라 필터 차이 때문에 서울 사람들이 모두 파랗게, 부산 사람들이 모두 노랗게 보이는 것과 비슷하다. Data integration(데이터 통합)은 batch effect를 제거하면서 실제 생물학적 차이는 보존하는 것을 목표로 한다(그림 5-4e~g). 대표적인 방법으로 Harmony(Korsunsky et al., 2019)와 scVI(single-cell variational inference, 단일 세포 변분 추론, Lopez et al., 2018)가 있다. Harmony는 PCA 공간에서 세포들의 embedding(좌표)을 반복적으로 수정하여 서로 다른 batch의 세포들이 같은 cluster 안에 고르게 섞이도록 하고 scVI는 딥러닝 기반의 generative model(생성 모델)을 이용하여 각 세포의 데이터를 batch effect가 제거된 latent space(잠재 공간)로 변환한다. 이 외에도 Seurat의 anchor 기반 integration, BBKNN, Scanorama 등 다양한 방법들이 개발되어 있다. 여러 기관에서 생성한 데이터를 하나의 분류 체계로 합치는 BICCN 같은 컨소시엄에는 이런 data integration 방법들이 필요하다.

![그림 5-4. Batch effect의 보정 전과 후](../assets/figures/chapter5_figure4.png)

**그림 5-4. Batch effect의 보정 전과 후.** 가상의 예로 만든 두 batch의 세포 840개에 Harmony를 적용한 결과다. (a) 두 실험실에서 온 시료와 다섯 세포 유형. (b, c) 보정 전 UMAP을 batch(b)와 세포 유형(c)에 따라 칠했다. 숫자는 cluster 번호다. Microglia를 뺀 네 세포 유형이 batch에 따라 둘로 갈라진다. (d) 보정 전 cluster 9개는 모두 한 batch의 세포로만 이루어진다. (e, f) Harmony로 보정한 뒤의 UMAP. (g) 보정 뒤에는 cluster가 5개로 줄고 네 cluster에 두 batch가 섞인다. Batch 2에만 있던 microglia는 보정 뒤에도 따로 남는다.

# BICCN: 뇌의 세포 인구조사

2017년 미국 국립보건원(National Institutes of Health)은 BICCN을 출범시켰다. BICCN의 목표는 뇌의 모든 세포 유형을 체계적으로 분류하고 각 세포 유형을 transcriptome, epigenome(후성유전체), 형태, electrophysiology(전기생리학) 특성 등 여러 측면에서 기술하는 것이었다. 중심은 마우스의 뇌 전체였고 인간과 비인간 영장류의 뇌에서는 같은 방법을 쓸 수 있는지를 함께 시험했다. 국가가 주기적으로 수행하는 인구조사처럼 뇌 안에 어떤 세포들이 얼마나 존재하는지를 파악하는 일이어서 cell census(세포 인구조사)라는 이름이 붙었다. BICCN 이전에는 연구실마다 다른 기준으로 세포 유형에 이름을 붙여서 같은 세포가 연구실마다 다른 이름으로 불렸고 그래서 서로 다른 연구의 결과를 견주기도 어려웠다. BICCN에는 수십 개 기관의 연구자 수백 명이 참여해 표준화된 방법으로 데이터를 생성했다. 데이터는 논문이 나오기 전에 분기마다 공개 저장소에 올려 전 세계 연구자들이 자유롭게 쓰도록 했다(Hawrylycz et al., 2023).

BICCN의 첫 대규모 성과는 2021년 10월 Nature에 실린 primary motor cortex(일차 운동 피질) 논문들이다(BICCN, 2021). 마우스, 마모셋, 인간의 같은 피질 영역을 여러 방법으로 측정해 세포 유형을 하나의 체계로 정리했다. 2023년 10월에는 Science와 자매지에 스무 편이 넘는 논문이 동시에 발표되면서 범위가 인간 뇌 전체와 발달기로 넓어졌다. 이때 성인 인간 뇌 전체의 transcriptome 아틀라스(Siletti et al.)와 임신 초기 태아 뇌를 단일 세포 수준에서 분석한 아틀라스(Braun et al.)가 나왔다. Chromatin accessibility(크로마틴 접근성) 아틀라스(Li et al.)와 DNA methylation(메틸화) 및 3D genome 아틀라스(Tian et al.)도 함께 발표되었다. 개체 간 변이 연구(Johansen et al.)와 영장류 비교 연구(Jorstad et al.)도 같은 묶음에 들어 있다. 이 책의 Part 2는 이 여섯 편을 중심으로 다룬다. BICCN의 후속 사업인 BICAN(BRAIN Initiative Cell Atlas Network)은 2022년에 시작되었고 인간 뇌의 세포 아틀라스를 더 큰 규모로 만들고 있다.


**References**

Macosko, E. Z., Basu, A., Satija, R., Nemesh, J., Shekhar, K., Goldman, M., ... & McCarroll, S. A. (2015). Highly parallel genome-wide expression profiling of individual cells using nanoliter droplets. *Cell*, 161(5), 1202-1214. doi:10.1016/j.cell.2015.05.002

Tang, F., Barbacioru, C., Wang, Y., Nordman, E., Lee, C., Xu, N., ... & Surani, M. A. (2009). mRNA-Seq whole-transcriptome analysis of a single cell. *Nature Methods*, 6(5), 377-382. doi:10.1038/nmeth.1315

Picelli, S., Björklund, Å. K., Faridani, O. R., Sagasser, S., Winberg, G., & Sandberg, R. (2013). Smart-seq2 for sensitive full-length transcriptome profiling in single cells. *Nature Methods*, 10(11), 1096-1098. doi:10.1038/nmeth.2639

Klein, A. M., Mazutis, L., Akartuna, I., Tallapragada, N., Veres, A., Li, V., ... & Kirschner, M. W. (2015). Droplet barcoding for single-cell transcriptomics applied to embryonic stem cells. *Cell*, 161(5), 1187-1201. doi:10.1016/j.cell.2015.04.044

Zheng, G. X. Y., Terry, J. M., Belgrader, P., Ryvkin, P., Bent, Z. W., Wilson, R., ... & Bielas, J. H. (2017). Massively parallel digital transcriptional profiling of single cells. *Nature Communications*, 8(1), 14049. doi:10.1038/ncomms14049

Bakken, T. E., Hodge, R. D., Miller, J. A., Yao, Z., Nguyen, T. N., Aevermann, B., ... & Tasic, B. (2018). Single-nucleus and single-cell transcriptomes compared in matched cortical cell types. *PLOS ONE*, 13(12), e0209648. doi:10.1371/journal.pone.0209648

Habib, N., Avraham-Davidi, I., Basu, A., Burks, T., Shekhar, K., Hofree, M., ... & Regev, A. (2017). Massively parallel single-nucleus RNA-seq with DroNc-seq. *Nature Methods*, 14(10), 955-958. doi:10.1038/nmeth.4407

Thrupp, N., Sala Frigerio, C., Wolfs, L., Skene, N. G., Fattorelli, N., Poovathingal, S., ... & Fiers, M. (2020). Single-Nucleus RNA-Seq Is Not Suitable for Detection of Microglial Activation Genes in Humans. *Cell Reports*, 32(13), 108189. doi:10.1016/j.celrep.2020.108189

Osorio, D., & Cai, J. J. (2021). Systematic determination of the mitochondrial proportion in human and mice tissues for single-cell RNA-sequencing data quality control. *Bioinformatics*, 37(7), 963-967. doi:10.1093/bioinformatics/btaa751

Traag, V. A., Waltman, L., & van Eck, N. J. (2019). From Louvain to Leiden: guaranteeing well-connected communities. *Scientific Reports*, 9(1), 5233. doi:10.1038/s41598-019-41695-z

Korsunsky, I., Millard, N., Fan, J., Slowikowski, K., Zhang, F., Wei, K., ... & Raychaudhuri, S. (2019). Fast, sensitive and accurate integration of single-cell data with Harmony. *Nature Methods*, 16(12), 1289-1296. doi:10.1038/s41592-019-0619-0

Lopez, R., Regier, J., Cole, M. B., Jordan, M. I., & Yosef, N. (2018). Deep generative modeling for single-cell transcriptomics. *Nature Methods*, 15(12), 1053-1058. doi:10.1038/s41592-018-0229-2

Hawrylycz, M., Martone, M. E., Ascoli, G. A., Bjaalie, J. G., Dong, H.-W., Ghosh, S. S., ... & Zingg, B. (2023). A guide to the BRAIN Initiative Cell Census Network data ecosystem. *PLOS Biology*, 21(6), e3002133. doi:10.1371/journal.pbio.3002133

BICCN (BRAIN Initiative Cell Census Network). (2021). A multimodal cell census and atlas of the mammalian primary motor cortex. *Nature*, 598(7879), 86-102. doi:10.1038/s41586-021-03950-0

Siletti, K., Hodge, R., Mossi Albiach, A., Lee, K. W., Ding, S.-L., Hu, L., ... & Linnarsson, S. (2023). Transcriptomic diversity of cell types across the adult human brain. *Science*, 382(6667), eadd7046. doi:10.1126/science.add7046

Braun, E., Danan-Gotthold, M., Borm, L. E., Lee, K. W., Vinsland, E., Lönnerberg, P., ... & Linnarsson, S. (2023). Comprehensive cell atlas of the first-trimester developing human brain. *Science*, 382(6667), eadf1226. doi:10.1126/science.adf1226

Li, Y. E., Preissl, S., Miller, M., Johnson, N. D., Wang, Z., Jiao, H., ... & Ren, B. (2023). A comparative atlas of single-cell chromatin accessibility in the human brain. *Science*, 382(6667), eadf7044. doi:10.1126/science.adf7044

Tian, W., Zhou, J., Bartlett, A., Zeng, Q., Liu, H., Castanon, R. G., ... & Ecker, J. R. (2023). Single-cell DNA methylation and 3D genome architecture in the human brain. *Science*, 382(6667), eadf5357. doi:10.1126/science.adf5357

Johansen, N., Somasundaram, S., Travaglini, K. J., Yanny, A. M., Shumyatcher, M., Casper, T., ... & Miller, J. A. (2023). Interindividual variation in human cortical cell type abundance and expression. *Science*, 382(6667), eadf2359. doi:10.1126/science.adf2359

Jorstad, N. L., Song, J. H. T., Exposito-Alonso, D., Suresh, H., Castro-Pacheco, N., Krienen, F. M., ... & Bakken, T. E. (2023). Comparative transcriptomics reveals human-specific cortical features. *Science*, 382(6667), eade9516. doi:10.1126/science.ade9516


---

> **주요 용어 안내**
>
> **Droplet(기름 속의 작은 물방울)**: Microfluidics 칩에서 oil로 감싸 만드는 지름 약 0.1밀리미터의 물방울. 세포 하나와 bead 하나가 함께 들어간 droplet에서 그 세포의 mRNA에 같은 barcode가 붙는다.
>
> **Cell barcode(세포 바코드)와 UMI(unique molecular identifier)**: Cell barcode는 한 bead의 모든 primer가 공유하는 서열로 어느 세포의 mRNA인지를 알려 준다. UMI는 primer마다 다른 서열로, PCR로 늘어난 같은 분자의 read를 하나로 세게 해준다.
>
> **UMAP**: 수만 개의 유전자 발현 정보를 가진 세포를 2차원 지도 위의 점으로 표현하는 시각화 방법. 가까운 점들은 유전자 발현이 유사한 세포들이다. 멀리 떨어진 cluster 사이의 거리로는 차이의 크기를 알 수 없다.
>
> **Batch effect(배치 효과)**: 서로 다른 날, 다른 실험실에서 수행된 실험 사이에 생기는 기술적 차이. 같은 세포 유형이 실험 조건 차이 때문에 다른 집단처럼 보이는 현상이다.
>
> **단일 핵 RNA 시퀀싱(single-nucleus RNA sequencing, snRNA-seq)**: 핵만 분리하여 시퀀싱하는 방법. 냉동 보존된 postmortem tissue에도 적용할 수 있어 인간 뇌 아틀라스 연구에 널리 쓰인다.
