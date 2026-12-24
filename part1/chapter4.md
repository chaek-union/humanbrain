# Chapter 4. 유전자 co-expression network와 뇌 발달

앞 두 장에서는 뇌 발달의 전사체를 지도로 그리는 두 가지 방식을 살펴보았다. Kang et al.(2011) 연구는 16개 뇌 영역의 유전자 발현이 시간에 따라 어떻게 변하는지를 추적했다. BrainSpan의 Miller et al.(2014) 연구는 태아 중기의 피질을 층별로 나누어 각 층의 발현을 조사했다. 인간 유전체에는 약 20,000개의 단백질 코딩 유전자가 있고 그 대부분이 뇌에서 발현된다. 유전자를 하나씩 따로 기술하면 20,000개의 목록이 되어 전체 그림을 이해하기 어렵다. 음악을 이해하려면 화음과 멜로디의 구조를 봐야 하는 것처럼, 뇌 발달을 이해하려면 유전자들이 어떻게 함께 움직이는지를 봐야 한다. 두 연구에서도 함께 변하는 유전자끼리 묶는 분석을 했다. Kang et al. 연구에서는 29개, Miller et al.(2014) 연구의 신피질 표본에서는 42개의 유전자 묶음, 곧 모듈(module)이 나왔다. 모듈을 찾는 데 쓴 도구가 weighted gene co-expression network analysis(WGCNA)다.

WGCNA의 틀은 Bin Zhang과 Steve Horvath가 2005년에 제안했고(Zhang and Horvath, 2005) 같은 이름의 R 패키지로 널리 쓰인다(Langfelder and Horvath, 2008). 두 유전자가 여러 표본에 걸쳐 함께 올라가고 함께 내려가는 강한 상관관계(correlation)를 보인다면 두 유전자는 같은 생물학적 과정에 참여하거나 같은 조절을 받고 있을 가능성이 있다. 상관관계란 두 값이 함께 올라가고 함께 내려가는 경향을 수치로 나타낸 것이다. 키가 큰 사람이 발도 큰 경향이 있다면 키와 발 크기 사이에는 양의 상관관계가 있다. 이런 추론은 매일 같은 시간에 출근하고 같은 시간에 퇴근하는 두 사람을 보고 같은 직장에 다닌다고 짐작하는 것과 비슷하다. WGCNA는 이 추론을 모든 유전자 쌍에 적용하여 유전자를 모듈로 묶는다. 이 장에서는 WGCNA가 모듈을 만드는 단계를 따라간 뒤, 뇌 발달 시기별 모듈과 BrainVar 자료를 살펴본다. 마지막으로 기능을 모르는 유전자의 기능을 모듈로 추정하는 방법을 다룬다.


# 상관에서 네트워크로, 네트워크에서 모듈로

분석은 여러 단계를 거쳐 진행된다(그림 4-1). 먼저 모든 유전자 쌍 사이의 피어슨 상관계수(Pearson correlation coefficient)를 계산하여 상관행렬(correlation matrix)을 만든다. 20,000개의 유전자가 있다면 이 행렬의 크기는 20,000×20,000이 되고 각 칸에는 두 유전자의 발현 패턴이 얼마나 유사한지를 나타내는 숫자가 들어간다. 다음으로 상관계수를 거듭제곱하여 인접행렬(adjacency matrix)로 변환한다. 상관계수는 1을 넘지 않으므로 거듭제곱하면 1보다 작은 값은 모두 작아지고 작은 값일수록 훨씬 크게 줄어든다. 6제곱을 하면 0.9는 0.53으로 남지만 0.6은 0.05, 0.3은 0.0007이 된다(그림 4-1b). 노이즈에서 생긴 약한 상관은 이렇게 거의 0이 되고 강한 상관이 네트워크의 연결로 남는다. 기준값을 정해 연결이 있음과 없음으로 자르는 방법과 달리 WGCNA는 연결의 세기를 연속된 값으로 남기므로 이름에 weighted가 붙었다. 함께 오르내리는 유전자만 묶으려면 음의 상관을 0으로 두거나 0에 가까운 세기를 준다. 뒤에서 볼 BrainVar 분석에 쓴 signed network는 음의 상관에 0에 가까운 세기를 주는 방식이다.

인접행렬에서는 다시 topological overlap을 계산한다. Topological overlap은 두 유전자가 직접 연결된 세기에 네트워크에서 공유하는 이웃(neighbor)까지 더하여 0과 1 사이의 값으로 나타낸 것이다. 두 사람의 친밀도를 공통 친구가 얼마나 많은지까지 세어 가늠하는 것과 비슷하다. 그림 4-1c처럼 두 유전자에 각각 이웃이 넷씩 있다고 하자. 두 유전자가 직접 연결되어 있어도 이웃이 하나도 겹치지 않으면 topological overlap은 0.2에 그친다. 직접 연결이 없어도 이웃 넷을 모두 공유하면 0.8이 되고 둘 다 갖추면 1이 된다. 유전자 한 쌍의 상관계수는 측정 오차에 흔들리기 쉬운데, 공통 이웃을 함께 고려하면 관계의 세기를 더 안정적으로 추정할 수 있다. 모든 유전자 쌍의 값을 모은 행렬이 topological overlap matrix(TOM)다. 1에서 TOM을 뺀 값을 거리로 삼아 계층적 군집화(hierarchical clustering)를 적용하면 서로 강하게 연결된 유전자들이 나무의 한 가지에 모인다. 이 가지들을 dynamic tree cut 알고리즘으로 구분하면 co-expression 모듈이 나온다(그림 4-1d). 어느 모듈에도 들어가지 않는 유전자도 남는다.

![그림 4-1. WGCNA가 발현 값에서 모듈을 찾는 순서(가상의 예)](../assets/figures/chapter4_figure1.png)

**그림 4-1. WGCNA가 발현 값에서 모듈을 찾는 순서(가상의 예).** (a) 나이가 다른 뇌 표본에서 잰 유전자 네 개의 발현. Gene 1과 Gene 2가 함께 내려가고 Gene 3과 Gene 4가 함께 올라간다. 유전자의 색은 d와 e의 모듈 색과 같다. (b) 상관계수를 그대로 쓸 때(β = 1)와 6제곱할 때(β = 6)의 인접값. Gene 1과 Gene 2의 상관계수는 0.9다. 여기서는 음의 상관을 연결로 세지 않았다. (c) 유전자 A와 B의 topological overlap. 연결의 세기는 모두 1이다. (d) 모의 유전자 200개의 덴드로그램, 모듈과 TOM. 회색은 어느 모듈에도 들지 않은 유전자다. (e) 모듈의 네트워크와 hub gene, module eigengene(굵은 선)과 구성 유전자의 발현(가는 선), 모듈 유전자가 많이 발현되는 세포.

모듈이 정해지면 모듈마다 두 가지를 구한다(그림 4-1e). 하나는 module eigengene으로, 모듈에 속한 유전자들의 발현을 대표하는 값(첫 번째 주성분)이다. 유전자 수백 개의 발현을 곡선 하나로 줄여 주므로 모듈이 나이, 뇌 영역, 질환과 어떤 관계인지를 살필 때 쓴다. 다른 하나는 hub gene으로, 모듈 안에서 다른 유전자들과 가장 강하게 연결된 유전자다. 많은 노선이 모이는 공항 허브를 떠올리면 된다. Hub gene의 발현은 대체로 module eigengene과 상관이 높으므로 모듈의 생물학적 기능을 짐작하는 단서가 된다. 뇌 발달 네트워크에서는 전사인자(transcription factor)가 hub gene인 모듈이 보고되었다. Kang et al. 연구의 한 모듈에서는 *TBR1*, *FEZF2*, *FOXG1*, *SATB2*, *NEUROD6*, *EMX1* 같은 전사인자가 hub gene이었다. 다만 hub gene은 상관관계로 정해지므로 모듈의 다른 유전자를 조절한다는 증거는 되지 못한다(van Dam et al., 2018). Hub gene을 억제했을 때 모듈 전체가 변하는지는 실험으로 따로 확인해야 한다.


# 뇌 발달의 전사체 타임라인

WGCNA를 Kang et al. 연구([Chapter 2](chapter2.md))나 BrainSpan([Chapter 3](chapter3.md)) 같은 데이터에 적용하면 뇌 발달의 타임라인이 모듈 단위로 그려진다. 태아 초기에는 신경 생성(neurogenesis)이 한창이다. 신피질에서 세포 증식 유전자의 발현은 조사한 가장 이른 시기에 가장 높고 그 뒤로 낮아진다(그림 4-2a). 다음 절에서 다룰 BrainVar에서는 모듈에 M1부터 M19까지 번호를 붙였는데 그중 M2 모듈은 수정 후 10주(10 post-conception weeks, PCW) 무렵에 가장 높다(그림 4-2b). 이 모듈에는 세포 주기(cell cycle) 유전자와 neural progenitor cell(NPC, 신경 전구세포), radial glia(방사 글리아)에서 많이 발현되는 유전자가 모여 있다. NPC가 자신을 복제하거나 뉴런으로 분화하는 시기다. 새로 태어난 뉴런은 radial glia의 긴 돌기를 따라 뇌실 쪽에서 피질 표면 쪽으로 이동한다. 이동 중인 미성숙 뉴런에서 발현되는 [*DCX*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=DCX)(더블코르틴, doublecortin)는 16~19 PCW까지 늘었다가 아동기 초까지 줄어든다. 뉴런 발달 유전자가 많은 BrainVar의 M4 모듈도 18 PCW 무렵에 가장 높다. *DCX*나 [*LIS1*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=LIS1)에 변이가 생기면 뉴런이 제자리로 이동하지 못하여 피질의 주름이 줄어드는 lissencephaly(무뇌회증)가 생긴다.

![그림 4-2. 발달 프로그램마다 다른 발현 시기](../assets/figures/chapter4_figure2_v2.png)

**그림 4-2. 발달 프로그램마다 다른 발현 시기.** 회색 띠는 late-fetal transition(19 PCW부터 생후 6개월까지)이고 점선은 출생이다. (a) 신피질에서 본 세포 증식, *DCX*, 시냅스 발달, 수상돌기 발달, 수초화의 발현 곡선. *DCX*는 유전자 하나이고 나머지는 유전자 집합의 첫 번째 주성분이며 각각의 최댓값을 100%로 나타냈다. (b) BrainVar의 모듈 네 개. 세로축은 모듈마다 범위가 다르고 오른쪽에는 모듈 유전자가 많이 발현되는 세포 유형의 일부를 그렸다. 회색 모듈은 여러 세포 유형에 걸쳐 있다. 논문의 곡선에서 20세까지를 공통 나이 축으로 옮겼다. (Kang et al. 2011의 Figure 5d와 Werling et al. 2020의 Figure 3C를 바탕으로 다시 그림)

제자리를 찾아간 뉴런들은 축삭(axon)을 뻗고 수상돌기(dendrite)를 펼치며 이웃 세포들과 시냅스를 형성한다. 시냅스란 두 뉴런 사이의 연결 지점으로, 전기 신호가 화학적 신호로 바뀌어 다음 세포로 전달되는 관문이다. 신피질에서 시냅스와 수상돌기 발달 유전자의 발현은 태아 중기의 후반부터 영아기 후반까지 가파르게 늘고 그 뒤로는 거의 일정하게 유지된다. BrainVar의 M19 모듈도 19 PCW 이후 크게 늘어나며 시냅스 신호 전달 유전자와 글리아에서 많이 발현되는 유전자를 함께 담고 있다. 출생 후의 뇌는 시냅스를 성인보다 많이 만들었다가 일부를 제거하는데 이 과정을 시냅스 가지치기(synaptic pruning)라고 한다. 인간 전전두 피질에서 수상돌기 가시(dendritic spine)의 밀도는 아동기에 성인의 2~3배에 이르고 사춘기에 줄기 시작하여 20대까지 계속 감소한다(Petanjek et al., 2011). 전사체에는 이 감소가 뚜렷하게 나타나지 않는다. 시냅스 발달 유전자의 발현은 아동기 후기와 청소년기에도 크게 줄지 않으므로 유전자 발현만으로 시냅스 수의 변화를 읽어 내기는 어렵다. 가지치기에는 microglia(미세아교세포)가 관여한다. 마우스의 망막과 시상을 잇는 회로에서는 보체 단백질(complement proteins)이 시냅스에 붙고 microglia가 보체 수용체로 이를 인식하여 시냅스를 탐식한다(Stevens et al., 2007; Schafer et al., 2012).

수초화(myelination)는 신경 섬유를 수초라는 지방질 막으로 감싸는 과정이다. 수초가 형성되면 전기 신호가 더 빠르고 안정적으로 전달된다. 신피질의 수초화 유전자 발현은 출생을 전후하여 빠르게 늘고 영아기 후반에서 아동기 초 사이에 최댓값에 가까워진다. 수초가 실제로 쌓이는 기간은 이보다 훨씬 길다. 인간 대뇌 피질의 수초는 청소년기를 지나 성인기 초까지 계속 늘어난다(Miller et al., 2012). 발현이 최댓값에 이른 뒤에도 구조의 변화는 오래 이어진다. BrainVar에는 발달하는 동안 발현이 크게 변하지 않거나 서서히 늘어나는 모듈도 있다. 미토콘드리아 기능 유전자가 많은 M13과 M14, 세포가 자신의 성분을 분해하는 macroautophagy 유전자가 많은 M17이 그 예다. M18은 19 PCW 이후에 늘어 성인기 초까지 높게 유지되며 면역 반응 유전자와 글리아, 혈관 세포에서 많이 발현되는 유전자를 담고 있다.


# BrainVar의 유전체와 전사체

2020년에 이 연구 흐름에 개인 유전체 정보를 더한 데이터셋이 발표되었다(Werling et al., 2020). BrainVar는 PsychENCODE 컨소시엄의 일환으로 구축되었으며 배외측 전전두 피질(dorsolateral prefrontal cortex, DLPFC)에서 채취한 176명의 조직으로 전장 유전체 시퀀싱(whole-genome sequencing)과 벌크 RNA-seq를 수행했다. 기증자의 나이는 6 PCW부터 20세까지다. 10 PCW보다 이른 표본에서는 DLPFC가 아직 구분되지 않아 전두부의 대뇌벽(cerebral wall)을 썼다. 전장 유전체 시퀀싱이란 각 개인의 DNA 전체를 읽어내는 것이고 RNA-seq는 그 조직에서 발현되는 RNA의 서열을 읽어 유전자마다 발현량을 재는 것이다. 두 가지 데이터를 같은 개인에서 얻었으므로 유전 변이와 유전자 발현의 연관을 직접 분석할 수 있다. 한 사람의 설계도(유전체)와 그것이 실제로 어떻게 읽혔는지(전사체)를 나란히 놓고 비교하는 셈이다. Kang et al. 연구를 비롯한 이전 연구에서도 유전자형과 발현을 함께 분석했다. BrainVar에서는 태아 초기부터 성인기 초까지를 한 가지 방법으로 분석하여 변이의 효과가 시기에 따라 달라지는지를 물을 수 있게 되었다.

이 데이터로 expression quantitative trait locus(eQTL)를 찾았다. [Chapter 2](chapter2.md)에서 보았듯이 eQTL 분석이란 "A라는 DNA 변이를 가진 사람들은 B 유전자가 다른 사람들보다 높게(또는 낮게) 발현된다"는 통계적 연관성을 찾는 것이다. BrainVar에서는 8,421개 유전자의 발현과 연관된 eQTL 252,629개가 나왔다. 이 가운데 64.1%는 출생 전과 후에 모두 효과가 나타나는 constant eQTL이다(그림 4-3a). 출생 전의 효과가 유의하게 더 큰 prenatal-predominant eQTL이 9.8%, 출생 후의 효과가 유의하게 더 큰 postnatal-predominant eQTL이 3.7%를 차지한다. 나머지 22.4%에서는 한쪽 시기의 효과가 더 큰 경향만 보였다. 효과의 크기는 시기에 따라 달랐지만 출생 전과 후에 방향이 반대인 eQTL은 하나도 없었다. 시기별 분석에는 출생 전 표본 112명과 출생 후 표본 60명을 썼다. 표본이 늘면 constant eQTL의 일부에서도 시기에 따른 차이, 특히 출생 후에 더 큰 효과가 드러날 것으로 예상된다(Werling et al., 2020). Prenatal-predominant eQTL은 태아 뇌에서 주로 작동하는 조절 요소(regulatory element)에 변이가 있을 가능성을 보여 준다. 출생 전과 후의 조직은 세포 구성도 다르므로 어떤 조절 요소가 어느 세포에서 작동하는지는 따로 확인해야 한다.

BrainVar에서 드러난 또 하나의 결과는 1만 2천 개 이상의 유전자가 겪는 late-fetal transition이다. DLPFC에서 발현되는 유전자 23,782개 가운데 5,143개는 태아기에 높다가 낮아지고(falling) 6,934개는 낮다가 높아진다(rising)(그림 4-3b). 둘을 합하면 12,077개로 발현되는 유전자의 약 절반이며 여기에는 단백질을 만들지 않는 noncoding 유전자도 들어 있다. 변화는 19 PCW 무렵에 시작하여 출생을 지나 생후 6개월 무렵까지 이어진다. 대부분은 발현량이 늘거나 줄어드는 변화였고 한쪽 시기에만 발현되는 유전자는 rising 유전자 중 621개, falling 유전자 중 95개였다. 같은 기간에 radial glia와 NPC, 미성숙한 뉴런의 비율은 줄고 성숙한 뉴런과 글리아의 비율은 늘어난다(그림 4-3c). 세포 구성의 변화는 late-fetal transition의 주요 원인으로 꼽힌다. 세포 구성의 변화와 세포 안의 발현 변화를 구분하려면 같은 시기의 단일 세포 데이터가 필요하다. 출생을 전후한 전사체의 큰 변화는 Kang et al. 연구와 Li et al.(2018) 연구에서 먼저 보고되었다. BrainVar에서는 그 변화를 유전자별 궤적으로 나누고 유전 변이의 효과와 함께 볼 수 있게 되었다.

![그림 4-3. 시기에 따라 효과가 다른 eQTL과 late-fetal transition](../assets/figures/chapter4_figure3.png)

**그림 4-3. 시기에 따라 효과가 다른 eQTL과 late-fetal transition.** (a) 출생 전(왼쪽)과 출생 후(오른쪽)의 유전자형별 발현(가상의 예). 가로선은 중앙값이다. 아래 막대는 BrainVar에서 찾은 eQTL 252,629개의 구성이다. (b) BrainVar에서 발현된 유전자의 세 가지 궤적과 유전자 수. (c) 전환 전과 후의 피질을 이루는 세포. 세포의 수와 위치는 실제 비율과 층을 나타내지 않으며 이동 중인 뉴런은 이해를 돕기 위해 함께 그렸다. Inhibitory neuron과 microglia는 전환 전의 피질에도 있다. (Werling et al. 2020의 Figure 2B, 2G, 2H와 본문의 eQTL 수를 바탕으로 다시 그림)


# 기능 미상 유전자의 기능 추정

Co-expression network 분석으로 기능이 알려지지 않은 유전자의 기능을 추론할 수 있다. 기능이 잘 알려진 유전자들과 함께 모듈을 이루는 유전자라면 그 기능에 관여할 가능성이 있다는 논리다. 영어로는 guilt by association이라고 하며 함께 어울리는 사람을 보고 그 사람을 판단한다는 뜻이다. 예를 들어 시냅스 형성 유전자가 많은 모듈에 기능 미상 유전자가 들어 있다면 그 유전자 역시 시냅스 형성에서 역할을 할 것이라는 가설을 세울 수 있다(그림 4-4a). 항상 목수들과 어울려 다니고 목공소에서 시간을 보내는 사람을 목수라고 짐작하는 것과 같다. 이 짐작은 틀릴 수 있다. 모듈에 속한 유전자 가운데 그 모듈의 대표 기능과 관련된 유전자가 20%에 못 미치는 경우도 많다(van Dam et al., 2018). 따라서 기능은 그 유전자를 없애거나 줄이는 실험으로 확인해야 한다. Co-expression network는 수만 개의 유전자 중 어디서부터 실험을 시작할지 우선순위를 정하는 데 쓰인다.

유전자들이 같은 모듈에 모이는 이유는 여러 가지다. 같은 전사인자에 의해 조절되는 유전자들은 함께 반응한다(그림 4-4b). 같은 발달 과정에 필요한 유전자들은 같은 시기에 켜진다. 같은 세포 유형에서 발현되는 유전자들도 한 모듈에 모인다. 벌크 조직에서는 표본마다 뉴런의 비율이 다르면 뉴런에서 발현되는 유전자들이 서로 조절 관계가 없어도 함께 오르내리기 때문이다(그림 4-4c). 따라서 전사인자가 모듈의 hub gene이어도 모듈의 다른 유전자들을 직접 조절하는지는 실험으로 확인한다. ChIP-seq(크로마틴 면역침전 시퀀싱, chromatin immunoprecipitation sequencing)는 특정 단백질이 유전체의 어느 위치에 결합하는지를 전장 유전체 수준에서 밝히는 기술이다. CRISPR 스크리닝은 수많은 유전자를 세포마다 하나씩 끄거나 켜서 어떤 유전자가 원하는 표현형에 영향을 미치는지를 대규모로 시험하는 방법이다.

![그림 4-4. 기능을 모르는 유전자의 가설과 co-expression의 두 가지 이유(가상의 예)](../assets/figures/chapter4_figure4.png)

**그림 4-4. 기능을 모르는 유전자의 가설과 co-expression의 두 가지 이유(가상의 예).** (a) Gene X는 시냅스 유전자들과 발현이 비슷하여 시냅스 모듈에 들어간다. 시냅스에서 일한다는 가설을 세우고 CRISPR로 Gene X를 없앤 뉴런의 시냅스 수를 대조군과 비교하여 확인한다. (b) 같은 전사인자(TF)가 두 유전자를 조절하면 발현이 함께 변한다. (c) 두 유전자가 모두 뉴런에서 발현되면 표본에 든 뉴런의 비율에 따라 발현이 함께 변한다.

BrainVar의 데이터는 PsychENCODE Knowledge Portal에 등록되어 있다(자료 번호 syn21557948). 특정 유전자의 발현이 발달의 어느 시점에 어느 방향으로 변하는지, 그리고 그 발현과 연관된 유전 변이가 있는지를 176명의 데이터에서 확인할 수 있다. 2011년 Kang et al. 연구에서는 인간 뇌의 유전자가 언제, 어디서, 얼마나 발현되는지를 기술했다. 2020년 BrainVar에서는 개인 간의 유전적 차이가 그 발현에 어떤 영향을 미치는지를 발달 시기별로 분석했다. 발달 시기별 eQTL은 질환 연구에도 쓰인다. BrainVar에서는 조현병과 연관된 유전체 자리 108개 중 13개가 eQTL과 같은 변이를 가리키는 것으로 추정되었고 그중 두 개는 prenatal-predominant eQTL이었다. 이런 자리에서는 변이가 태아기의 유전자 발현을 거쳐 질환에 영향을 준다는 가설을 세울 수 있다. 같은 변이를 가리킨다고 해서 그 유전자가 질환의 원인이라고 할 수는 없으므로 실험으로 확인해야 한다.


**References**

Werling, D. M., Pochareddy, S., Choi, J., An, J. Y., Sheppard, B., Peng, M., ... & Sestan, N. (2020). Whole-genome and RNA sequencing reveal variation and transcriptomic coordination in the developing human prefrontal cortex. *Cell Reports*, 31(1), 107489. doi:10.1016/j.celrep.2020.03.053

Kang, H. J., Kawasawa, Y. I., Cheng, F., Zhu, Y., Xu, X., Li, M., ... & Sestan, N. (2011). Spatio-temporal transcriptome of the human brain. *Nature*, 478(7370), 483-489. doi:10.1038/nature10523

Miller, J. A., Ding, S. L., Sunkin, S. M., Smith, K. A., Ng, L., Szafer, A., ... & Lein, E. S. (2014). Transcriptional landscape of the prenatal human brain. *Nature*, 508(7495), 199-206. doi:10.1038/nature13185

Langfelder, P., & Horvath, S. (2008). WGCNA: an R package for weighted correlation network analysis. *BMC Bioinformatics*, 9(1), 559. doi:10.1186/1471-2105-9-559

Zhang, B., & Horvath, S. (2005). A general framework for weighted gene co-expression network analysis. *Statistical Applications in Genetics and Molecular Biology*, 4(1). doi:10.2202/1544-6115.1128

van Dam, S., Võsa, U., van der Graaf, A., Franke, L., & de Magalhães, J. P. (2018). Gene co-expression analysis for functional classification and gene-disease predictions. *Briefings in Bioinformatics*, 19(4), 575-592. doi:10.1093/bib/bbw139

Petanjek, Z., Judaš, M., Šimić, G., Rašin, M. R., Uylings, H. B. M., Rakic, P., & Kostović, I. (2011). Extraordinary neoteny of synaptic spines in the human prefrontal cortex. *Proceedings of the National Academy of Sciences*, 108(32), 13281-13286. doi:10.1073/pnas.1105108108

Stevens, B., Allen, N. J., Vazquez, L. E., Howell, G. R., Christopherson, K. S., Nouri, N., ... & Barres, B. A. (2007). The classical complement cascade mediates CNS synapse elimination. *Cell*, 131(6), 1164-1178. doi:10.1016/j.cell.2007.10.036

Schafer, D. P., Lehrman, E. K., Kautzman, A. G., Koyama, R., Mardinly, A. R., Yamasaki, R., ... & Stevens, B. (2012). Microglia sculpt postnatal neural circuits in an activity and complement-dependent manner. *Neuron*, 74(4), 691-705. doi:10.1016/j.neuron.2012.03.026

Miller, D. J., Duka, T., Stimpson, C. D., Schapiro, S. J., Baze, W. B., McArthur, M. J., ... & Sherwood, C. C. (2012). Prolonged myelination in human neocortical evolution. *Proceedings of the National Academy of Sciences*, 109(41), 16480-16485. doi:10.1073/pnas.1117943109

Li, M., Santpere, G., Imamura Kawasawa, Y., Evgrafov, O. V., Gulden, F. O., Pochareddy, S., ... & Sestan, N. (2018). Integrative functional genomic analysis of human brain development and neuropsychiatric risks. *Science*, 362(6420), eaat7615. doi:10.1126/science.aat7615


---

> **주요 용어 안내**
>
> **WGCNA(weighted gene co-expression network analysis)**: 여러 표본에서 유전자 발현 패턴이 유사한 유전자들을 그룹(모듈)으로 묶는 분석 방법. 함께 올라가고 함께 내려가는 유전자들이 같은 생물학적 과정에 참여하고 있을 가능성이 있다는 원리에 기반한다.
>
> **Topological overlap**: 두 유전자의 직접 연결과 공통 이웃을 함께 세어 0과 1 사이로 나타낸 관계의 세기. WGCNA는 이 값으로 유전자를 모듈로 나눈다.
>
> **Co-expression 모듈**: WGCNA로 발견된 유전자 그룹. 모듈에 포함된 유전자들의 기능과 발현 시기를 분석하면 그 모듈이 어떤 생물학적 과정이나 세포 유형을 반영하는지 추론할 수 있다.
>
> **Hub gene**: Co-expression 모듈 안에서 다른 유전자들과 가장 강하게 연결된 유전자. 공항의 허브처럼 많은 연결이 모이는 곳으로, 모듈의 기능을 이해하는 단서가 된다.
>
> **eQTL(expression quantitative trait locus)**: 유전자형에 따라 유전자의 발현량이 달라지는 유전체 자리. 유전 변이가 뇌 기능에 영향을 주는 경로를 추적하는 데 쓰인다.
>
> **Late-fetal transition**: 19 PCW 무렵부터 생후 6개월 무렵까지 뇌 전사체가 대규모로 바뀌는 현상. BrainVar에서는 발현되는 유전자의 약 절반이 이 기간에 늘거나 줄었다.
