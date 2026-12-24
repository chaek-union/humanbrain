# Chapter 3. BrainSpan과 태아 뇌 전사체

Kang et al. 2011 연구([Chapter 2](chapter2.md))는 인간 뇌의 전사체를 발달 시기와 뇌 영역에 따라 체계적으로 조사했다. 조사한 유전자 17,565개 가운데 86%가 뇌에서 발현되었고 그중 90%는 뇌 영역이나 시기에 따라 발현이 달랐다. 하지만 그 연구는 뇌 영역을 16개로 나누었을 뿐 각 영역 안의 층은 나누지 않았다. 발달 중인 뇌의 피질은 층(layer)으로 구성되어 있다. 각 층에는 서로 다른 세포 유형이 있으며 그 세포들이 서로 다른 유전자를 발현한다. 대뇌 피질 조각 하나를 통째로 갈아서 RNA를 뽑으면 바깥에 있는 세포의 신호와 안쪽에 있는 세포의 신호가 뒤섞여 나온다. 2014년 Allen Institute for Brain Science의 Miller와 동료들이 풀려고 한 문제는 층 사이의 발현 차이를 측정하는 일이었다. 이 연구소는 조디 앨런(Jody Allen)과 마이크로소프트 공동창업자 폴 앨런(Paul Allen)이 2003년에 세웠다. 먼저 만든 Allen Mouse Brain Atlas는 성체 마우스 뇌에서 유전자 약 20,000개의 발현을 in situ hybridization(ISH)으로 매핑한 데이터베이스다(Lein et al. 2007). ISH는 표지한 탐침(probe)을 조직 절편의 특정 RNA에 결합시켜 어떤 세포에서 어떤 유전자가 발현되는지를 현미경으로 볼 수 있게 하는 기술이다. 그다음 단계로 이 연구소는 Yale University, University of Southern California를 비롯한 여러 대학과 컨소시엄을 이루어 발달 중인 인간 뇌의 전사체 지도를 만들었고 그 결과물이 BrainSpan Atlas of the Developing Human Brain이다. Miller et al. 연구는 이 프로젝트에서 임신 중기의 태아 뇌를 다룬 부분으로 Kang et al.과 상보적이었다. Kang et al. 연구가 시간 축을 따라 여러 뇌 영역의 전사체를 훑었다면 Miller et al. 연구는 발달 중인 피질의 층 구조를 해부학적 정밀도로 분리하여 각 층이 어떤 유전자를 발현하는지 밝히려 했다.


# Laser microdissection과 층별 RNA

발달 중인 태아 뇌의 피질에는 두께가 0.1 mm에 못 미치는 층도 있어서 손으로 특정 층만 정밀하게 잘라내기가 어렵다. 이 문제를 해결하기 위해 연구진은 laser microdissection(레이저 미세절제, LMD)이라는 기술을 사용했다. LMD는 현미경으로 조직 절편을 들여다보면서 레이저 빔으로 원하는 부위만 정확하게 절제하는 기술이다. 연구진은 얼린 뇌를 14 µm 두께로 잘라 PEN(polyethylene naphthalate) 막 슬라이드에 올리고 층이 구분되도록 옅게 염색한 다음 레이저로 원하는 층을 잘라냈다. 잘라낸 조각은 RNA 추출용 완충액에 바로 모았다(그림 3-1). 연구에 사용된 표본은 총 4개의 태아 뇌였다. 수정 후 15주 1개, 16주 1개, 21주 2개로 모두 임신 중기(mid-gestational period)에 해당한다. 임신 중기는 대뇌 피질의 층 구조가 형성되는 시기다. 뇌실대(ventricular zone, VZ)와 뇌실하대(subventricular zone, SVZ)에서 새로 만들어진 뉴런들이 밖으로 이주하여 피질판(cortical plate, CP)을 쌓아가는 과정이 한창 진행 중이고 각 층이 해부학적으로 구분되기 시작하는 단계다. 전구세포도 여전히 활발하게 분열하므로 전구세포가 모인 층과 뉴런이 쌓이는 층을 한 표본에서 함께 볼 수 있다. 네 표본 모두 왼쪽 반구는 LMD와 마이크로어레이 분석에 사용했다. 오른쪽 반구는 15주와 21주 표본에서 하나씩 골라 ISH에 사용했다. 마이크로어레이에서 어떤 층에 많다고 나온 유전자가 조직에서도 그 층에 보이는지를 ISH로 확인할 수 있었다.

각 표본에서 LMD로 분리한 해부학적 영역은 약 300개에 달했다. 연구진은 영역마다 RNA를 추출하고 증폭한 뒤 마이크로어레이로 분석했다. 피질뿐 아니라 해마, 편도체, 시상, 소뇌, 뇌간의 여러 하위 구조들도 포함되었다. 유전자 발현 측정에는 약 6만 개의 탐침을 올린 맞춤 제작 칩인 custom 64K Agilent 마이크로어레이를 사용했다. 발달 중인 신피질에서는 RefSeq에 주석이 달린 유전자의 약 95%가 발현되는 것으로 검출되었다. 같은 칩으로 분석한 성인 뇌에서는 84%였다. 다만 84%는 다른 연구가 성인 뇌의 여러 영역에서 얻은 값이라 두 비율을 바로 비교하기 어렵다. 연구진은 MRI(자기공명영상, magnetic resonance imaging)와 DWI(확산 강조 영상, diffusion weighted imaging) 자료도 함께 공개했다. 나이가 비슷한 다른 태아 뇌 3개를 고해상도로 촬영한 것으로 전사체 자료와 함께 뇌의 구조를 확인할 수 있는 해부학 참고 자료다.

![그림 3-1. 태아 뇌에서 층별 RNA를 얻는 과정](../assets/figures/chapter3_figure1_v2.png)

**그림 3-1. 태아 뇌에서 층별 RNA를 얻는 과정.** 왼쪽 반구의 절편을 PEN 막 슬라이드에 올리고 원하는 층만 레이저로 잘라 RNA를 추출한 뒤 마이크로어레이로 분석했다. 15주와 21주 표본의 오른쪽 반구 절편은 ISH에 사용해 층별로 많이 발현되는 유전자의 위치를 조직에서 확인했다. 뇌 절편의 분홍색은 피질판 쪽, 청록색은 뇌실을 둘러싼 발아 층 쪽이다. 수정 후 주 수(post-conceptual weeks)는 pcw로 적었다. (Miller et al. 2014의 Figure 1을 바탕으로 다시 그림)


# 아홉 개의 층과 층마다 다른 유전자 발현

연구진은 발달 중인 피질을 아홉 개의 층으로 나누어 잘랐고 층마다 뚜렷한 발현 특징을 확인했다. 성인의 대뇌 피질은 여섯 개의 층으로 구성되어 있지만 발달 중인 태아 피질에는 이 여섯 층이 아직 완성되지 않은 상태에서 뉴런을 만들고 이주시키는 여러 개의 임시적인 구획(transient zones)이 존재한다. 연구진이 나눈 아홉 개 층은 뇌실 쪽부터 VZ, 안쪽 뇌실하대(inner subventricular zone, SZi), 바깥쪽 뇌실하대(outer subventricular zone, SZo), 중간대(intermediate zone, IZ), 판밑층(subplate, SP), 안쪽 피질판(inner cortical plate, CPi), 바깥쪽 피질판(outer cortical plate, CPo), 변연대(marginal zone, MZ), 그리고 뇌를 덮는 연막(pia) 바로 아래의 연막하 과립층(subpial granular zone, SG)이었다(그림 3-2). SVZ를 SZi와 SZo 두 층으로 나눈 것이다. 이 중 성인 피질의 층으로 이어지는 것은 1층이 되는 MZ와 2~6층이 되는 CP이고 VZ, SVZ, SP 같은 층들은 발달이 끝나면 층으로 남지 않는다. 건물을 짓는 동안에만 세워 두는 비계와 비슷하다. 층 사이의 차이는 표본 전체를 비교했을 때에도 드러났다. 비지도 분석(unsupervised analysis)이란 컴퓨터에게 "이것은 VZ, 저것은 SVZ"라고 미리 알려주지 않고 데이터의 유사도만으로 표본을 나누거나 배열하도록 하는 방식이다. 비지도 분석의 하나인 다차원 척도법(multidimensional scaling)으로 모든 유전자의 발현값을 써서 표본들을 2차원에 배열하자 전구세포가 분열하는 발아 층(germinal zones)인 VZ, SZi, SZo의 표본과 분열을 마친 세포가 많은 층의 표본이 첫 번째 축을 따라 갈라졌다. 층의 이름표를 써서 층 사이의 차이가 가장 큰 유전자 100개를 고른 뒤 군집화(clustering)하자 16주와 21주 모두에서 표본들이 자신이 속한 층에 따라 묶였다.

![그림 3-2. 임신 중기 태아 피질의 아홉 층과 층별 마커 유전자](../assets/figures/chapter3_figure2_v2.png)

**그림 3-2. 임신 중기 태아 피질의 아홉 층과 층별 마커 유전자.** 가운데 기둥에는 각 층에 많은 세포를 그렸고 오른쪽의 점은 21주 표본의 ISH에서 신호가 보인 위치를 단순하게 나타낸 것이다. 점은 층 전체의 신호를 뜻하며 특정 세포의 위치가 아니다. 원본 ISH에서는 SZo와 SZi를 나누어 표시하지 않았으므로 *EOMES*와 *PAX6*의 점도 두 층에 고르게 그렸다. 이 층들은 태아기의 구획이며 성인 피질의 1~6층과 다르다. 수정 후 21주(임신 주 수로 약 23주)의 피질이므로 VZ의 radial glia는 돌기가 SZo에서 끝나는 truncated radial glia(tRG)로 그렸다([Chapter 9](../part3/chapter9.md); Nowakowski et al. 2016). 층의 두께는 실제 비율이 아니고 논문에서 절제하지 않은 섬유층 두 개는 뺐다. (Miller et al. 2014의 Figure 2를 바탕으로 다시 그림)

연구진은 21주 표본 두 개에서 공통으로 특정 층에 많이 발현되는 유전자(layer-enriched genes)를 약 2,000개 찾았다. 층마다 그 층에 특이적인 유전자가 있었지만 SZi의 발현 양상은 이웃한 SZo, VZ와 겹치는 경향이 있었다. 연구진은 이 유전자들 중 일부를 골라 ISH로도 같은 층에서 발현되는지 확인했다. MZ와 SG에서는 [*CALB2*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=CALB2)(단백질 이름은 calretinin)가 높이 발현되었는데 *CALB2*는 피질 바깥쪽 경계에 위치하는 Cajal-Retzius cell(카잘-레치우스 세포)의 마커다. 이 세포들은 리엘린(reelin)이라는 단백질을 분비하여 뉴런이 층을 이루는 과정에 관여하고 피질 층화가 완성된 후에는 대부분 사라진다. *LMO4*는 CPo와 CPi에서, *FOXP1*은 CPi에서 신호가 나타났다. VZ에서는 [*GFAP*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=GFAP)(glial fibrillary acidic protein)가 발현되었는데 연구진은 이 신호가 radial glia(방사 글리아)를 표시하는 것으로 보았다. 신경발생 초기의 radial glia는 한쪽 끝이 뇌실 표면에, 다른 쪽 끝이 피질 표면에 붙어 있는 긴 세포다. 뉴런을 만드는 전구세포이면서 새로 태어난 뉴런들이 뇌의 깊은 곳에서 피질 바깥쪽으로 이동할 때 사다리처럼 이동 경로가 된다. 발아 층에서는 neural progenitor cell(신경 전구세포, NPC)에서 발현되는 *PAX6*와 [*EOMES*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=EOMES)(단백질 이름은 TBR2)가 높게 나타났다. *PAX6*는 주로 radial glia에서, *EOMES*는 주로 intermediate progenitor cell(중간 전구세포, IPC)에서 발현된다고 알려져 있다(Englund et al. 2005). 이 마커들은 이전부터 알려져 있었지만 이 연구에서는 신피질의 약 25개 영역마다 아홉 층을 따로 잘라 발현을 한꺼번에 비교했다.


# 인간과 마우스의 차이

마우스는 유전자를 조작하기 쉽고 임신 기간이 짧고 윤리적 제약이 인간 조직보다 훨씬 덜해서 뇌 발달 연구에서 가장 많이 사용되는 모델 동물이다. 인간과 마우스의 차이를 보여 주는 한 예가 *PAX6*의 발현 패턴이다. 마우스에서 *Pax6*는 주로 VZ의 radial glia에서 발현되고 SVZ에서는 급격히 줄어든다. 인간에서는 SVZ에서도 *PAX6*가 높게 발현된다. PAX6는 NPC의 운명 결정에 관여하는 전사인자(transcription factor)인데 전사인자란 다른 유전자들의 발현을 켜고 끄는 단백질이다. 이 패턴 차이는 인간과 마우스에서 SVZ에 있는 전구세포의 구성이 다르다는 것을 시사하며 마우스 모델에서 얻은 결과를 인간에 그대로 적용하기 어려울 수 있다는 경고이기도 했다. *DKK1*과 *HCRTR2*는 인간의 SP에 많았지만 마우스의 SP에서는 발현이 보이지 않았고 반대로 *Trh*와 *Nxph4*는 마우스의 SP에만 많았다. SVZ의 바깥쪽과 안쪽을 비교한 결과는 예상과 달랐다. 인간의 바깥쪽 SVZ, 곧 SZo는 outer radial glia(바깥쪽 방사 글리아, oRG)라는 전구세포가 많이 존재하는 구역이다. 이 oRG는 피질 표면 쪽으로 뻗은 돌기는 있지만 뇌실 표면에는 닿지 않는다는 점에서 VZ의 radial glia와 다르다. 이 세포들은 2010년 인간의 바깥쪽 SVZ에서 보고되었고 피질의 확장에 기여했을 것으로 제안되었다(Fietz et al. 2010; Hansen et al. 2010). 마우스에는 뚜렷한 바깥쪽 SVZ가 없고 oRG도 드물다(그림 3-3; Wang et al. 2011; Pollen et al. 2015). 그런데 Miller et al. 연구에서 SZo와 SZi의 전사체 차이는 작았다. 15주와 16주 표본에서 두 구획 사이에 뚜렷한 차이를 보인 SVZ 유전자는 SZi에 많은 39개와 SZo에 많은 8개뿐이었다. 한 가지 가능한 설명은 oRG와 다른 SVZ 전구세포가 비슷한 유전자 발현 프로그램을 공유하고 소수의 유전자에서만 다르다는 것이다. 혹은 LMD로 분리한 조각 하나에 여러 종류의 세포가 섞여 있어 세포 사이의 차이가 가려졌을 가능성도 배제할 수 없다. 2015년에는 VZ와 SVZ의 세포를 단일 세포 RNA-seq으로 하나씩 분석하자 oRG가 다른 전구세포와 어떤 유전자에서 다른지가 더 구체적으로 드러났다. 이 분석에서 *HOPX*, *TNC*, *PTPRZ1*, *FAM107A*처럼 oRG에서 많이 발현되는 유전자들이 확인되었다(Pollen et al. 2015).

![그림 3-3. 마우스와 인간의 태아 피질에서 전구세포가 있는 층](../assets/figures/chapter3_figure3_v2.png)

**그림 3-3. 마우스와 인간의 태아 피질에서 전구세포가 있는 층.** 인간 피질에는 두꺼운 바깥쪽 SVZ가 있고 그 안에 oRG가 많다. 마우스에는 뚜렷한 바깥쪽 SVZ가 없고 oRG도 드물어 그리지 않았다. 기둥 옆의 띠는 *PAX6*(마우스 *Pax6*)가 주로 발현되는 층이다. 뇌실에 닿는 ventricular radial glia(vRG)는 신경발생 초기의 모양으로 그렸다. 인간에서는 임신 주 수(gestational week)로 17주 무렵부터 이 세포의 돌기가 연막까지 이어지지 않고 바깥쪽 SVZ에서 끝난다(Nowakowski et al. 2016). 두 뇌의 크기, 층의 두께와 세포 수는 실제 비율이 아니다. (Hansen et al. 2010의 Figure 5e와 Miller et al. 2014를 바탕으로 다시 그림)


# 전두-측두 전사 구배

전사체 분석에서 드러난 또 하나의 패턴은 전두-측두 전사 구배(fronto-temporal transcriptional gradient)였다. 대뇌 피질의 전사체 프로파일은 전두엽에서 두정엽과 후두엽을 지나 측두엽까지 피질의 윤곽을 따라가며 점진적으로 변한다(그림 3-4). 구배(gradient)란 무지개처럼 색이 뚝 끊기지 않고 연속적으로 이어지는 것을 말하는데 피질에서도 같은 유전자의 발현량이 이 축을 따라 서서히 높아지거나 낮아진다. 이 구배는 발아 층과 분열 후 층(post-mitotic layers) 모두에서 관찰되었다. 대부분의 층에서 전두엽 쪽에서 더 높게 발현되는 유전자가 측두엽 쪽에서 더 높게 발현되는 유전자보다 많았다. CPi에서는 두 수가 비슷했고 SP에서는 반대였다. 나중에 전두엽이 될 부위와 측두엽이 될 부위는 뉴런이 아직 만들어지는 임신 중기에 이미 유전자 발현이 서로 다르므로 피질의 영역화(regionalization)는 이 시기에 분자 수준에서 진행되고 있는 것으로 보인다. 전두엽 쪽 유전자가 더 많은 비대칭은 MZ, CPo, SZo에서 가장 뚜렷해 인간 전전두 피질의 확장과 관련될 수 있지만 발달 시기의 차이를 반영할 수도 있다. 시각 피질에서는 excitatory neuron(흥분성 뉴런)이 가장 많이 만들어지는 시기가 전두엽보다 늦다.

![그림 3-4. 태아 피질의 전두-측두 전사 구배](../assets/figures/chapter3_figure4.png)

**그림 3-4. 태아 피질의 전두-측두 전사 구배.** (a) 구배는 전두엽에서 두정엽과 후두엽을 지나 측두엽으로 이어진다. 원의 색은 이 축에서의 위치를 나타내며 위치는 전두엽과 측두엽이 만나는 검은 점을 중심으로 잰 각도로 정했다. (b) 발현량이 이 위치와 함께 변하는 유전자(R > 0.5)의 수를 층마다 전두엽 쪽(rostral)에서 더 높은 것과 측두엽 쪽(caudal)에서 더 높은 것으로 나누어 논문의 값으로 나타냈다. 네 뇌에서 공통으로 나타난 유전자만 포함했고 SG의 수는 논문에 없다. (Miller et al. 2014의 Figure 5를 바탕으로 다시 그림)


# 공개된 자료와 층별 유전자 목록

두 연구의 데이터는 모두 BrainSpan 포털(brainspan.org)에 공개되었고 전 세계의 연구자들이 자신의 관심 유전자가 어느 층에서, 어느 시점에, 어느 영역에서 발현되는지 한 곳에서 조회할 수 있게 되었다. BrainSpan 포털은 이후 뇌 발달 연구에서 널리 쓰이는 공용 자료가 되었다. 약 2,000개의 층별 유전자 목록은 유전자의 기능을 추론하는 단서가 된다. 기능이 알려지지 않은 유전자(uncharacterized gene)가 VZ에서 특이적으로 발현된다면 그 유전자가 NPC의 유지나 자기 재생(self-renewal)에 관여할 가능성을 생각해볼 수 있다. SP에서 특이적으로 발현되는 유전자라면 피질 회로가 만들어지는 초기 단계에 관여할 가능성이 있다. 이전 장에서 다룬 co-expression network(공발현 네트워크) 분석으로 유전자의 기능을 추론할 때도 연구자는 함께 발현되는 유전자들이 같은 일을 하고 있을 것이라고 가정한다. Miller et al. 연구도 피질 표본 526개로 co-expression network를 만들어 유전자를 42개 모듈로 나누었는데 대부분의 모듈이 특정 층이나 나이에 따른 변화와 대응했다.


**References**

Miller, J. A., Ding, S. L., Sunkin, S. M., Smith, K. A., Ng, L., Szafer, A., ... & Lein, E. S. (2014). Transcriptional landscape of the prenatal human brain. *Nature*, 508(7495), 199-206. doi:10.1038/nature13185

Kang, H. J., Kawasawa, Y. I., Cheng, F., Zhu, Y., Xu, X., Li, M., ... & Sestan, N. (2011). Spatio-temporal transcriptome of the human brain. *Nature*, 478(7370), 483-489. doi:10.1038/nature10523

Lein, E. S., Hawrylycz, M. J., Ao, N., Ayres, M., Bensinger, A., Bernard, A., ... & Jones, A. R. (2007). Genome-wide atlas of gene expression in the adult mouse brain. *Nature*, 445(7124), 168-176. doi:10.1038/nature05453

Englund, C., Fink, A., Lau, C., Pham, D., Daza, R. A., Bulfone, A., ... & Hevner, R. F. (2005). Pax6, Tbr2, and Tbr1 are expressed sequentially by radial glia, intermediate progenitor cells, and postmitotic neurons in developing neocortex. *Journal of Neuroscience*, 25(1), 247-251. doi:10.1523/JNEUROSCI.2899-04.2005

Fietz, S. A., Kelava, I., Vogt, J., Wilsch-Bräuninger, M., Stenzel, D., Fish, J. L., ... & Huttner, W. B. (2010). OSVZ progenitors of human and ferret neocortex are epithelial-like and expand by integrin signaling. *Nature Neuroscience*, 13(6), 690-699. doi:10.1038/nn.2553

Hansen, D. V., Lui, J. H., Parker, P. R. L., & Kriegstein, A. R. (2010). Neurogenic radial glia in the outer subventricular zone of human neocortex. *Nature*, 464(7288), 554-561. doi:10.1038/nature08845

Wang, X., Tsai, J. W., LaMonica, B., & Kriegstein, A. R. (2011). A new subtype of progenitor cell in the mouse embryonic neocortex. *Nature Neuroscience*, 14(5), 555-561. doi:10.1038/nn.2807

Pollen, A. A., Nowakowski, T. J., Chen, J., Retallack, H., Sandoval-Espinosa, C., Nicholas, C. R., ... & Kriegstein, A. R. (2015). Molecular identity of human outer radial glia during cortical development. *Cell*, 163(1), 55-67. doi:10.1016/j.cell.2015.09.004

Nowakowski, T. J., Pollen, A. A., Sandoval-Espinosa, C., & Kriegstein, A. R. (2016). Transformation of the radial glia scaffold demarcates two stages of human cerebral cortex development. *Neuron*, 91(6), 1219-1227. doi:10.1016/j.neuron.2016.09.005


---

> **주요 용어 안내**
>
> **Laser microdissection(레이저 미세절제, LMD)**: 현미경으로 조직을 관찰하면서 레이저 빔으로 원하는 부위만 정밀하게 잘라내는 기술. 메스로는 분리하기 어려운 얇은 조직 층을 개별적으로 수집할 수 있다.
>
> **In situ hybridization(ISH)**: 표지한 탐침을 조직 절편의 특정 RNA에 결합시켜 그 위치를 현미경으로 보는 기술. 어떤 세포에서 어떤 유전자가 발현되는지를 공간적으로 보여준다.
>
> **Radial glia(방사 글리아)**: 피질 표면 쪽으로 긴 돌기를 뻗는 전구세포. VZ의 radial glia는 뇌실 표면에 붙어 있고 신경발생 초기에는 돌기가 피질 표면까지 닿는다. 새로 태어난 뉴런이 이동하는 경로를 제공하며 동시에 뉴런을 만들어내는 신경 줄기세포 역할도 한다. Outer radial glia(바깥쪽 방사 글리아, oRG)는 뇌실 표면에 닿지 않고 바깥쪽 SVZ(SZo)에 많은 radial glia다.
>
> **전사 구배(transcriptional gradient)**: 뇌의 한쪽에서 다른 쪽으로 갈수록 유전자 발현 패턴이 연속적으로 변하는 현상.
>
> **비지도 분석(unsupervised analysis)**: 컴퓨터에게 사전 정보를 주지 않고 데이터의 유사도만으로 표본을 나누거나 배열하도록 하는 분석 방법. 표본의 이름표를 쓰지 않으므로 데이터 자체의 구조를 볼 수 있다.
