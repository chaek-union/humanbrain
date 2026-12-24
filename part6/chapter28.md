# Chapter 28. 오가노이드의 미래

뇌 오가노이드(organoid) 연구에는 세 가지 기술이 함께 쓰인다. 단일 세포 유전체학은 오가노이드의 세포를 유형별로 나누고 CRISPR 유전자 편집은 특정 유전자의 기능을 바꾸며 인공지능(AI)은 여기서 나온 많은 데이터에서 규칙을 찾는다. 세 기술을 함께 쓰면 유전자를 하나씩 결손시키면서 그 유전자가 뇌 발달의 어느 단계에 어떤 영향을 미치는지를 세포 하나하나에서 추적할 수 있다. 수십 개의 유전자를 한꺼번에 바꾸어 결과를 비교하고 그 데이터로 인간 뇌 발달의 유전자 회로를 추정할 수도 있다. 이런 실험의 바탕은 isogenic 대조군이다. 두 세포주가 관심 있는 변이 하나만 다르고 나머지 유전체는 같다면 두 세포주의 차이를 그 변이의 효과로 해석할 수 있다. 환자의 induced pluripotent stem cell(유도만능줄기세포, iPSC)에서 문제가 되는 변이를 CRISPR로 교정한 세포주와 교정하지 않은 원래 세포주를 나란히 오가노이드로 만들면, 그 변이가 신경 발달에 미치는 효과를 직접 비교할 수 있다 (그림 28-1a). 척수성 근위축증(spinal muscular atrophy)은 *SMN1*의 기능을 잃어 생긴다. 환자의 iPSC에서 남아 있는 비슷한 유전자 *SMN2*의 염기 하나를 *SMN1*과 같게 바꾸고 원래 세포주와 나란히 척수 오가노이드로 키운 연구가 이런 교정의 예다(Grass et al. 2024). 반대로 정상 세포주에 특정 변이를 CRISPR로 넣고 변이가 없는 세포주와 비교할 수도 있다(Kim et al. 2025). 이때 편집 과정을 거쳤지만 변이가 생기지 않은 세포주를 대조로 쓰기도 한다(Fleck et al. 2023). 이런 쌍을 쓰지 않고 서로 다른 사람에게서 온 세포주를 비교하면 다른 변이의 효과가 함께 섞인다 (그림 28-1b).

![그림 28-1. Isogenic 쌍을 만드는 두 방향](../assets/figures/chapter28_figure1.png)

**그림 28-1. Isogenic 쌍을 만드는 두 방향.** (a) 왼쪽은 변이를 가진 환자의 iPSC에서 CRISPR로 변이를 교정한 세포주와 편집하지 않은 세포주를, 오른쪽은 변이가 없는 사람의 iPSC에 같은 변이를 넣은 세포주와 편집하지 않은 세포주를 각각 오가노이드로 키운 쌍이다. 사람과 세포주에 붙인 막대는 유전체를 뜻하며 검은 표시는 관심 변이, 회색 눈금은 사람마다 다른 나머지 변이다. 같은 사람에게서 온 세포주는 회색 눈금이 모두 같다. 이상적인 isogenic 쌍은 관심 변이만 다르므로 두 오가노이드의 차이를 그 변이의 효과로 해석할 수 있다. 실제 실험에서는 편집 과정을 거쳤지만 변이가 들어가지 않은 세포주를 대조로 쓰기도 한다(Fleck et al. 2023). (b) 서로 다른 두 사람의 세포주를 비교하면 관심 변이 말고도 많은 변이가 함께 달라서, 오가노이드의 차이가 그 변이 때문인지 유전 배경 때문인지 가릴 수 없다. 변이가 있는 오가노이드를 작게 그린 것은 가상의 phenotype(표현형)이다. 단면의 rosette는 ventricle(뇌실) 비슷한 빈 곳(lumen)을 radial glia(방사 글리아)가 둘러싼 구조이고 바깥 띠는 뉴런이다. 띠의 주름은 모식이다. 편집의 분자 기전은 30장에서 다룬다. (가상의 예. 실제 예로는 *SMN1*의 기능을 잃은 척수성 근위축증 환자의 iPSC에서 남아 있는 *SMN2*의 염기 하나를 *SMN1*과 같게 바꾼 Grass et al. 2024와, 대조 iPSC에서 *GLI3*를 결손시킨 Fleck et al. 2023이 있다)


# 오가노이드와 CRISPR를 이용한 유전자 기능 해부

오가노이드에서 CRISPR 편집을 쓰는 방식은 두 가지다. 첫째는 유전자 하나를 골라, 그 유전자가 어느 발달 단계에서 어떤 세포 유형에 영향을 미치는지를 자세히 보는 방식이다. *GLI3* knockout iPSC 세포주와 편집 과정만 거친 대조 세포주로 오가노이드를 만들어 비교한 실험이 그 예다. GLI3가 없는 오가노이드에서는 피질 운명의 세포가 줄었고 이어진 분석에서 GLI3의 regulome(유전자 발현을 조절하는 요소와 그 표적 유전자의 전체) 두 가지가 구분되었다(Fleck et al. 2023). 둘째는 수십 개에서 수백 개의 유전자를 한 번에 바꾸는 pooled CRISPR 스크린이다. 각 세포에 서로 다른 guide RNA(gRNA)를 넣고 나중에 단일 세포 시퀀싱으로 어떤 유전자가 결손된 세포가 어떤 운명을 택했는지를 거꾸로 추적한다(원리는 30장, 오가노이드 스크린은 31장). GLI3도 처음에는 transcription factor(전사인자) 20개를 함께 바꾼 pooled 스크린에서 피질 운명에 필요한 유전자로 나타났고 knockout 오가노이드에서 그 결과가 다시 확인되었다(27장). 발달 중인 오가노이드에는 여러 단계의 세포가 섞여 있다. 그래서 유전자에 perturbation(교란)을 주었을 때 특정 세포 유형의 비율이 변하는지, 특정 발달 단계에서만 효과가 나타나는지, 성숙한 뉴런의 전기생리 특성이 달라지는지를 따로 물을 수 있다. 앞의 두 질문에는 수만 개의 세포를 하나씩 분석하는 단일 세포 시퀀싱으로 답하고 전기생리 특성은 뉴런의 전기 활동을 따로 기록해 본다. 마우스 결손 실험에서는 살아 있는 뇌 전체에서 효과를 보고 오가노이드 실험에서는 인간 세포에서 세포 유형별로 유전자 기능을 본다.


# 신생 마우스 뇌에 이식한 인간 세포의 키메라 뇌

배양 접시의 오가노이드에는 혈관이 없고 면역 세포도 대개 없으며 실제 뇌가 받는 기계적 자극도 없다. 이 한계를 우회하는 방법이 chimeric brain(키메라 뇌)이다. 여기서 키메라 뇌는 인간 세포가 마우스 뇌 안에 들어가 마우스 세포와 섞여 사는 뇌를 말한다. 인간 stem cell(줄기세포)에서 만든 흩어진 신경 세포나 오가노이드 전체를 마우스 뇌에 이식하면(xenotransplantation, 이종 이식) 인간 세포는 마우스 뇌의 혈관, 면역 세포, 기계적 신호 속에서 발달하고 배양 접시에서보다 기능과 다양성이 나아진다(Jin et al. 2026). Rutgers 대학교 Peng Jiang 연구실은 neural progenitor cell(신경 전구세포, NPC)과 microglia(미세아교세포) progenitor를 함께 이식했다(Jin et al. 2026). Progenitor(전구세포)는 아직 최종 유형이 정해지지 않은 미성숙한 세포로, 조건에 따라 여러 종류의 세포로 분화한다. 연구진은 인간 iPSC와 human embryonic stem cell(인간 배아줄기세포, hESC)에서 두 가지 progenitor를 따로 만들었다. 첫째인 primitive neural progenitor cell(pNPC)은 뉴런과 astrocyte(성상세포), oligodendrocyte(희소돌기세포) lineage(계통)의 세포를 만든다. 둘째인 primitive macrophage progenitor(PMP)는 뇌의 면역 세포인 microglia가 된다. 두 progenitor는 1:1 비율로 섞여 생후 0일(P0) 면역 결핍 마우스의 hippocampus(해마)와 corpus callosum(뇌량)에 이식되었다 (그림 28-2a). 정상 마우스의 면역계는 인간 세포를 공격하므로 면역 결핍 마우스를 쓴다.

인간 *CSF1* 유전자를 넣은 면역 결핍 마우스(Rag2−/− IL2rγ−/− hCSF1KI, 논문의 hMAN 마우스)에서는 이식 7개월 뒤 인간 세포 가운데 55.5%가 NeuN+ 뉴런, 19.3%가 GFAP+ astrocyte, 6.0%가 IBA1+ microglia였다 (그림 28-2b). 18.8%는 OLIG2+였는데 OLIG2는 글리아 progenitor와 oligodendrocyte lineage를 함께 표시하는 마커다. Myelin(수초)이 정상인 이 뇌에서 pNPC는 글리아 가운데 주로 astrocyte lineage로 분화했다. Myelin 단백질 MBP를 만들지 못하는 shiverer 마우스(shi/shi × Rag2−/−, 논문의 hMON 마우스)에서는 이식 3개월 뒤 NG2+ 인간 oligodendrocyte precursor cell(희소돌기세포 전구세포, OPC)이 많이 있었고 MBP+ 성숙 oligodendrocyte도 일부 나타났다 (그림 28-2c). 인간 NG2를 염색해 두 계통을 비교하면 shiverer 마우스에 OPC가 더 많았다(Jin et al. 2026). 두 계통 모두에서 인간 뉴런, astrocyte, oligodendrocyte lineage 세포, microglia가 한 마우스 뇌 안에서 함께 자랐고 성숙 oligodendrocyte는 shiverer 마우스에서 확인되었다. 이식 3개월 뒤 hMAN 마우스의 인간 세포 23,994개를 단일 세포 RNA 시퀀싱으로 분석하자, 인간 astrocyte는 발달 중인 인간 뇌에서처럼 초기 progenitor 상태에서 성숙한 상태까지 다섯 단계로 나뉘었다. Ligand(리간드)와 receptor(수용체)의 발현으로 세포 사이의 신호를 추정한 분석에서는 뉴런과 astrocyte 사이의 NRXN-NLGN3 신호, microglia와 astrocyte 사이의 SPP1과 PTN-MK 신호가 두드러졌다(자세한 결과는 12장).

![그림 28-2. 인간 progenitor를 신생 마우스 뇌에 이식해 만든 키메라 뇌](../assets/figures/chapter28_figure2.png)

**그림 28-2. 인간 progenitor를 신생 마우스 뇌에 이식해 만든 키메라 뇌.** (a) 인간 iPSC나 hESC에서 primitive neural progenitor cell(pNPC)과 primitive macrophage progenitor(PMP)를 따로 만든 뒤, 낱개로 흩어진 세포를 1:1로 섞어 생후 0일(P0) 면역 결핍 마우스의 양쪽 반구 hippocampus와 corpus callosum에 주입했다(한 마리에 네 곳). 숙주로는 두 마우스 계통을 썼다. (b) 인간 *CSF1* 유전자를 넣은 Rag2−/− IL2rγ−/− hCSF1KI 마우스(논문의 hMAN 마우스)의 이식 7개월 뒤 sagittal(시상면) 단면. 검은 점은 인간 핵 항체(hN)로 표지된 인간 세포이고 흰 원은 주입 자리다((c)도 같다). 인간 세포는 주로 대뇌 피질과 hippocampus에 있었다. 인간 세포가 모인 자리에서 센 인간 세포 가운데 55.5%가 NeuN+ 뉴런, 19.3%가 GFAP+ astrocyte, 18.8%가 OLIG2+ 세포(글리아 progenitor와 oligodendrocyte lineage, 점선 테두리), 6.0%가 IBA1+ microglia였다(마우스 4마리). (c) Myelin 단백질 MBP를 만들지 못하는 shiverer 마우스(shi/shi × Rag2−/−, 논문의 hMON 마우스)의 이식 3개월 뒤. 인간 세포 가운데 57.6%가 NeuN+, 25.7%가 OLIG2+, 10.3%가 GFAP+, 5.3%가 IBA1+였다(마우스 3마리). NG2+ 인간 OPC(점선 테두리)가 많았고 MBP+ 인간 oligodendrocyte(실선 테두리)도 일부 있었다. (b)와 (c)는 마우스 계통과 시점이 모두 다르므로 백분율의 차이를 계통의 효과로 해석할 수 없다. hMAN 마우스도 이식 2개월 뒤에는 OLIG2+가 26.2%, GFAP+가 10.3%였다. 색을 칠한 세포는 인간 세포, 흰 세포는 마우스 세포이며 점의 수와 자리는 모식이다. 원문에서는 shiverer 마우스의 인간 세포가 더 넓게 퍼졌다. 세포 사이 신호의 결과는 12장에서 다룬다. (Jin et al. 2026의 Figure 1과 Figure 2를 바탕으로 다시 그림)


이 키메라 뇌에서는 인간 microglia와 인간 뉴런이 함께 자라므로 두 세포 사이의 상호작용을 볼 수 있다. Microglia는 뇌의 macrophage(대식세포)로, synaptic pruning(시냅스 가지치기), neuroinflammation(신경 염증), 세포 잔해 제거에 관여한다. Synaptic pruning은 발달 중에 필요 이상으로 만들어진 시냅스를 없애는 과정이다(13장). 오가노이드 안에서 생긴 인간 microglia의 돌기 안에서 시냅스 단백질이 관찰된 적이 있다(Ormel et al. 2018). Jiang 연구실은 앞서 인간 microglia만 이식한 키메라 뇌에서 microglia가 시냅스 단백질을 삼킨 모습을 super-resolution(초해상도) 영상으로 보였다(Xu et al. 2020). 연구진은 7개월 된 hMAN 마우스의 고정 뇌 절편을 super-resolution microscopy로 찍어 3차원으로 재구성했다. 이때 시냅스 앞쪽의 소포에 있는 단백질 synaptophysin을 인간 것만 골라 표지했다. 표지된 점들은 인간 microglia 안에도 들어 있었다. 저자들은 이 점들을 인간 microglia가 인간 시냅스 단백질을 삼킨 흔적으로 해석했다(Jin et al. 2026).


# 오가노이드 기술의 현재 한계와 극복 방향

첫 번째 장애물은 혈관의 부재다. 실제 뇌에서는 촘촘한 혈관망이 산소와 영양분을 공급한다(15장). 혈관이 없는 오가노이드에서는 산소와 영양분이 확산으로만 전달되므로 오가노이드가 일정한 크기를 넘으면 안쪽 세포가 죽기 시작한다(Mansour et al. 2018; Qian et al. 2020). 상하수도 없이 커진 도시가 중심부부터 망가지는 것과 비슷하다. 혈관이 없는 피질 오가노이드도 지름 3.5~4 mm까지 자라지만 배양 70일에는 세포의 약 35%가 죽어 가는 세포의 표지(TUNEL)를 보였다(Cakir et al. 2019) (그림 28-3a). 여러 연구실이 혈관 세포를 오가노이드에 넣으려 하고 있다. 혈관 세포를 함께 배양하면 오가노이드 안에 관 모양의 구조가 생길 수 있다(Mansour et al. 2018). Stem cell의 일부가 endothelial cell(내피세포)로의 분화를 이끄는 transcription factor ETV2를 발현하게 하면 오가노이드 안에 혈관 유사 구조가 생긴다(Cakir et al. 2019). ETV2로 혈관 유사 구조를 만든 오가노이드(vascularized organoid, 혈관화 오가노이드)는 배양 120일에도 세포 죽음이 적었다 (그림 28-3b). 배양 80~90일에 기록한 뉴런의 전기 활동도 혈관 유사 구조가 없는 오가노이드보다 성숙했다(Cakir et al. 2019). 오가노이드를 통째로 생체 뇌에 이식하는 것도 혈관 문제를 푸는 길이다. 성체 마우스 뇌에 이식한 오가노이드에는 이식 뒤 2주 안에 숙주의 혈관이 들어왔고 혈관이 들어오지 않은 이식편은 살아남지 못했다(Mansour et al. 2018) (그림 28-3b).

![그림 28-3. 혈관이 없는 오가노이드의 산소 부족과 이를 줄이는 세 방법](../assets/figures/chapter28_figure3.png)

**그림 28-3. 혈관이 없는 오가노이드의 산소 부족과 이를 줄이는 세 방법.** (a) 혈관이 없는 피질 오가노이드(hCO)의 단면. 산소와 영양분은 배양액에서 표면을 거쳐 확산으로만 들어온다. 오가노이드는 지름 3.5~4 mm까지 자랐지만 배양 70일에는 세포의 약 35%가 죽어 가는 세포의 표지(TUNEL)를 보였고 120일에는 저산소 표지(HIF-1α)를 보이는 영역이 약 42%였다(Cakir et al. 2019). 두 측정은 서로 다른 시점의 결과다. 30일 단면의 크기, 죽은 세포의 수와 자리, 저산소 영역의 모양은 모식이고 확산을 나타내는 화살표는 70일 단면에만 그렸다. (b) 왼쪽 두 방법은 배양 접시 안의 결과, 오른쪽은 생체 안의 결과다. Stem cell이 transcription factor ETV2를 발현하게 만든 오가노이드에서는 이 세포들이 혈관 유사 관을 만들었고 120일의 저산소 영역은 약 2.5%였다. 지름은 혈관 유사 관이 없는 오가노이드와 비슷했다(Cakir et al. 2019). 55~60일 된 오가노이드를 300 µm 두께로 잘라 막 위에 올리고 배양액을 막 아래에만 두면 절편이 공기와 배양액의 경계에 놓인다. 이 air-liquid interface(기액 계면, ALI) 배양에서는 통째로 키운 오가노이드보다 죽는 세포가 적었고 axon(축삭) 다발이 절편 안팎으로 자랐다(Giandomenico et al. 2019). 40~50일 키운 오가노이드를 성체 면역 결핍(NOD-SCID) 마우스의 retrosplenial cortex(팽대뒤 피질)에 만든 빈 공간에 이식하면, 이식 뒤 5일(5 dpi)에는 이식편에 혈관이 없었고 7~10일에 숙주의 혈관이 들어오기 시작해 14일에는 이식편에 널리 퍼졌다. 이 혈관은 마우스에서 왔고 혈관이 들어오지 않은 이식편은 살아남지 못했다(Mansour et al. 2018). 이식편을 확대한 세 원에는 혈관만 그렸고 회색 테는 숙주의 뇌 조직이다. 흰 관은 혈액이 흐르지 않는 혈관 유사 관이고 붉은 관은 혈액이 흐르는 숙주 혈관이다. (Cakir et al. 2019의 Figure 1과 Supplementary Figure 2, Giandomenico et al. 2019의 Figure 1, Mansour et al. 2018의 Figure 1과 Figure 4를 바탕으로 다시 그림)

<iframe src="../assets/animations/organoid-oxygen-diffusion.html" title="인간 뇌 오가노이드의 산소 확산 한계, ALI 절편 배양, 성체 마우스 뇌 이식 비교" loading="lazy" style="display:block;width:100%;height:615px;margin:1.5em 0 1em;border:0">

![혈관 없는 통째 배양, 300 µm ALI 절편 배양, 성체 마우스 뇌 이식 세 조건의 산소 확산과 단면 농도 비교](../assets/animations/organoid-oxygen-diffusion.png)

</iframe>

위 애니메이션은 혈관이 없는 인간 뇌 오가노이드의 산소 확산과 세포 소비를 하나의 2차원 반응-확산 방정식으로 계산한 모의 결과로 세 조건을 견준다. 세 조건 모두 같은 확산 계수, 같은 세포 소비율, 같은 저산소 문턱을 쓰고 각 단면 아래에 같은 거리 축척과 같은 상대 산소 농도 축의 단면 곡선을 두었다. 이 모형에서 혈관이 없는 통째 오가노이드(배양 접시)는 반지름이 커질수록 바깥 세포가 산소를 먼저 소비해 중심의 산소 농도가 문턱 아래로 내려가고 모의 저산소 영역과 죽어 가는 세포가 안쪽에서 빠르게 늘어난다. 중심 농도가 문턱에 닿은 중간 크기에서 얇은 절편을 잘라 위쪽 공기와 아래쪽 배양액의 경계(ALI)에 두면 표면에서 가장 깊은 세포까지의 거리가 짧아져 혈관 없이도 확산만으로 단면 전체의 모의 산소 농도가 문턱 위로 올라간다. 두꺼운 3차원 오가노이드를 성체 마우스 뇌에 이식한 조건에서는 숙주 혈관이 아직 들어오지 않은 5 dpi 시점에 중심 농도가 문턱 아래로 떨어지지만 7~10 dpi에서 14 dpi로 가며 마우스 숙주 혈관이 안쪽으로 뻗어 들어오면 혈관 자리마다 산소 공급이 생겨 단면 전체의 모의 농도가 문턱 위로 회복된다. 실제 연구에서는 세 조건을 서로 다른 배양 시점과 프로토콜에서 따로 실험했다. 혈관이 없는 오가노이드의 중심부 저산소와 세포 죽음(Mansour et al. 2018; Cakir et al. 2019; Qian et al. 2020), 300 µm 두께로 잘라 막 위에서 키운 ALI 배양의 세포 죽음 감소(Giandomenico et al. 2019), 피질 오가노이드를 잘라 확산 한계를 우회하고 위층과 아래층의 뉴런이 나뉜 피질 층을 만든 배양(Qian et al. 2020), 성체 면역 결핍 마우스(NOD-SCID)의 retrosplenial cortex 이식 뒤 5 dpi, 7~10 dpi, 14 dpi에 걸친 마우스 숙주 혈관의 침투(Mansour et al. 2018)가 각 논문에서 보고되었다. 이 장면에 넣지 않은 ETV2 혈관 유사 관 방법(그림 28-3b)도 배양 접시에서 배양 120일의 저산소 영역을 크게 낮춘 예로 보고되었다(Cakir et al. 2019).


두 번째 장애물은 면역 세포의 부재다. Microglia는 발달 중에 NPC의 수를 조절하고 시냅스의 형성과 제거에 관여한다(Ormel et al. 2018). 뉴런과 astrocyte는 neuroectoderm(신경외배엽)에서 유래하지만 microglia는 yolk sac(난황낭)의 progenitor에서 생겨 임신 4.5~5.5주(GW) 무렵 뇌로 들어오는 것으로 추정된다(Schafer et al. 2023). 그래서 neuroectoderm으로 분화를 몰아가는 guided(유도) 오가노이드에는 microglia가 대개 없다. 다만 억제제를 쓰지 않는 unguided(비유도) 오가노이드에서는 함께 생긴 mesoderm(중배엽) progenitor가 microglia로 저절로 분화하기도 한다(Ormel et al. 2018). Microglia를 오가노이드에 넣는 방법은 크게 두 가지다. 하나는 태아 뇌에서 분리한 microglia(Popova et al. 2021)나 iPSC에서 따로 분화시킨 macrophage(Park et al. 2023)를 오가노이드와 함께 배양하는 것이다. 다른 하나는 microglia의 progenitor를 처음부터 오가노이드 분화 프로토콜에 넣는 것이다(Jin et al. 2026). 오가노이드에 넣은 microglia는 NPC의 증식을 줄이고 axon 형성을 늘렸으며(Park et al. 2023) radial glia의 DNA 손상과 세포 스트레스를 줄였다(Popova et al. 2021).

세 번째 장애물은 더딘 성숙이다. 오가노이드는 수개월 동안 태아기에 해당하는 상태에 머물고 피질 오가노이드를 250~300일 넘게 키워야 출생 전후의 전사 상태로 넘어간다(Gordon et al. 2021). 인간 뇌의 발달은 출생 뒤에도 이어지고 synaptic pruning과 myelination(수초화)도 출생 뒤에 계속된다. Myelination은 oligodendrocyte가 뉴런의 axon을 감싸 전기 신호가 훨씬 빠르게 전달되게 하는 과정이다(14장). 오가노이드의 성숙을 개선하는 배양법도 나왔다. 오가노이드를 얇게 잘라 공기와 배양액의 경계에서 키우는 ALI 배양은 산소 공급을 늘리려고 고안되었고 뉴런의 생존과 axon 성장을 개선했다(Giandomenico et al. 2019) (그림 28-3b). 잘라서 키운 피질 오가노이드는 임신 후기의 피질처럼 위층과 아래층의 뉴런이 나뉜 cortical plate(피질판)를 만들었다(Qian et al. 2020). 배양 접시의 오가노이드에는 생체 뇌에 있는 신경 연결이 없어 성숙이 제한된다(Revah et al. 2022). 신생 쥐의 somatosensory cortex(체감각 피질)에 이식한 오가노이드의 뉴런은 배양 접시의 뉴런보다 형태와 시냅스 특성이 더 복잡했다(Revah et al. 2022).


# High-throughput 스크리닝과 AI의 역할

오가노이드는 high-throughput 스크리닝(고처리량 스크리닝)에도 쓰이기 시작했다(Renner et al. 2020). High-throughput은 한 번에 수백, 수천 개의 시료를 처리한다는 뜻이다. 신약 개발에서 많은 화합물을 한꺼번에 시험할 때 이런 방법을 쓴다. 지금은 오가노이드를 만드는 데 수개월이 걸리고 분석에도 손이 많이 간다. 비용과 오가노이드 사이의 편차를 줄이려고 작은 회전 생물반응기가 개발되었다(Qian et al. 2016). 표준 96웰 플레이트에서 midbrain(중뇌) 오가노이드를 자동으로 만들고 키우며 영상으로 분석하는 과정도 나왔다(Renner et al. 2020). Morphogen(형태형성인자) 조합이 뇌 발달에 미치는 효과도 스크리닝의 대상이다. Morphogen 조절 물질 14가지를 시기와 조합을 달리해 처리하고 오가노이드를 70일 넘게 배양한 스크린(Amin et al. 2024)과, morphogen을 여러 시점, 농도, 조합으로 주고 단일 세포 RNA 시퀀싱으로 결과를 측정한 스크린(Sanchís-Calleja et al. 2025)이 그 예다. 이런 스크리닝이 더 널리 쓰이면 인간 뇌 발달에 필요한 유전자와 신호를 한 실험에서 많이 비교할 수 있다.

AI는 오가노이드 연구의 두 단계에 쓰일 수 있다. 첫째는 멀티오믹스(multi-omics) 데이터의 통합 분석이다. 오가노이드의 세포 하나에서 transcriptome(전사체)과 chromatin accessibility(크로마틴 접근성)를 함께 측정할 수 있고(Fleck et al. 2023) 여기에 이미징 데이터를 더할 수도 있다. 이런 데이터를 통합하면 세포 상태를 더 자세히 기술하고 cell fate(세포 운명)를 정하는 유전자 조절을 추론할 수 있다. 단일 세포 transcriptome을 해석하는 데에는 attention 메커니즘을 쓰는 transformer 구조의 foundation model인 Geneformer(Theodoris et al. 2023)와 scGPT(Cui et al. 2024)가 쓰이고 scGPT는 멀티오믹스 통합에도 쓰였다. 약 3,000만 개(Geneformer)와 3,300만 개(scGPT)의 단일 세포 transcriptome으로 미리 학습한 이 모델들은 세포 유형 분류와 새로운 데이터의 주석 달기에 쓰인다. 다만 추가 학습 없이 바로 쓰는 zero-shot 평가에서는 두 모델이 더 단순한 방법보다 못한 경우가 있었다(Kedzierska et al. 2025). 둘째는 실험 설계다. 특정 세포 유형의 비율을 높이거나 특정 발달 단계를 안정적으로 유도하는 morphogen 조합을 찾으려면 매우 많은 조건을 시험해야 한다(Amin et al. 2024). AI의 active learning(능동 학습) 알고리즘은 앞선 실험의 결과를 학습해 다음에 시험할 조건을 추천하므로 시험할 조건의 수를 줄이는 데 쓸 수 있다. 새 오가노이드 프로토콜이 어떤 세포를 얼마나 비슷하게 만드는지는 HNOCA 같은 대규모 아틀라스와 비교해 평가한다(He et al. 2024, 27장).

네 부분으로 된 human ascending somatosensory assembloid(인간 상행 체감각 어셈블로이드, hASA)에는 아직 빠진 경로가 많다(Kim et al. 2025, 26장). 이 어셈블로이드는 감각 신경, 척수, thalamus(시상), 피질로 이어지는 anterolateral spinothalamic tract(앞쪽가쪽 척수시상로) 하나를 재현했고 전체 감각 경로를 다루려면 다른 감각 뉴런과 다른 경로가 더 필요하다(Kim et al. 2025). 통증 경로만 해도 통증을 억제하는 하행 조절 경로가 빠져 있다. 이 경로는 midbrain의 periaqueductal gray(중뇌수도관주위회색질, PAG)에서 medulla(연수)의 rostral ventromedial medulla(RVM)를 거쳐 척수의 dorsal horn(등쪽 뿔)으로 내려간다(Heinricher et al. 2009). 마우스에서는 medial prefrontal cortex(안쪽 전전두 피질)와 anterior cingulate cortex(앞쪽 띠 피질)가 PAG로 보내는 입력이 placebo(위약)의 진통 효과에 필요했다(Livrizzi et al. 2026). 운동 경로를 완전히 재현하려면 소뇌와 basal ganglia(기저핵)를 도는 회로가 필요하고 인지 기능을 연구하려면 hippocampus와 피질의 연결이 필요하다. 이런 어셈블로이드는 만들기도 해석하기도 어렵겠지만 만들어지면 신경 경로 전체를 인간 세포에서 연구할 수 있을 것이다. hASA에서는 낱개 오가노이드에서 볼 수 없던 네 부분 사이의 동기화된 활동이 나타났으므로(Kim et al. 2025) 부분을 더 이은 어셈블로이드에서도 이런 활동을 찾아볼 수 있다. 어셈블로이드는 발달 중인 회로의 plasticity(가소성)를 연구하는 데에도 쓸 수 있다. Hebbian plasticity(헤브 가소성)는 함께 활동하는 뉴런 사이의 시냅스가 강해진다는 원리다. 신경 오가노이드에서는 고빈도 자극 뒤에 시냅스 신호가 오래 강해지는 long-term potentiation(장기 강화, LTP)과 오래 약해지는 long-term depression(장기 억압, LTD)이 이미 기록되었다(Zafeiriou et al. 2020). 여러 영역을 이은 어셈블로이드의 회로에서도 이런 plasticity가 나타나는지, 자발적 활동과 감각 자극의 패턴이 회로를 어떻게 다듬는지는 앞으로 실험할 질문이다.


# 의식과 윤리의 문제

인간 stem cell로 3차원 대뇌 조직을 만든 연구는 2008년에 있었고 2013년에 Lancaster와 Knoblich가 이런 조직에 cerebral organoid라는 이름을 붙였다(Lancaster et al. 2013; Sawai et al. 2019, 25장). 그 뒤 10여 년 동안 영역 특이적 오가노이드, 네 개 영역을 연결하는 어셈블로이드, 177만 개 세포를 통합한 아틀라스가 나왔고 인간 microglia 안의 인간 시냅스 단백질을 super-resolution 영상으로 보는 일도 가능해졌다. 오가노이드가 실제 뇌에 가까워지면서 윤리적 질문도 생겼다. 그 하나가 의식(consciousness)의 가능성이다. 오가노이드가 더 복잡해지고 전기 활동이 활발해지고 여러 영역의 회로가 함께 동기화된 활동을 보인다면 이 조직이 어떤 형태의 감각 경험을 가질 가능성을 물어야 한다(Sawai et al. 2019). 배양 7~9개월 된 unguided 오가노이드 10개 가운데 4개에서는 빛을 비추면 발화가 줄어드는 뉴런이 기록되었다(Quadrato et al. 2017, 25장). 빛이 photoreceptor(광수용체) 유사 세포에 직접 작용했는지는 가리지 못했다. 피질 오가노이드의 진동 활동이 조산아 뇌파의 특징을 닮았다는 연구(Trujillo et al. 2019)는 의식 논의에서 거론되었고 그 해석에는 논란이 있었다(Sawai et al. 2019). International Society for Stem Cell Research(ISSCR)의 2021 지침은 의식이나 통증 지각에 필요한 복잡성, 성숙도, 감각계와의 연결을 지금의 어떤 배양계도 이루지 못했다고 보았다(Lovell-Badge et al. 2021). 인간 뇌에는 뉴런이 약 860억 개 있지만(Azevedo et al. 2009) 세포 수만으로 의식을 판단할 수는 없다. 스마트폰 하나가 수십억 개의 트랜지스터를 포함해도 의식을 갖지 않는 것과 같다. 오가노이드가 무언가를 "경험"하는지는 아직 철학적 논쟁 대상이고(Sawai et al. 2019) 과학이 발전하는 대로 다시 다루어야 할 질문이다(Lovell-Badge et al. 2021).

배아 연구의 14일 규칙(14-day rule)은 인간 배아를 수정 뒤 14일 또는 primitive streak(원시선)이 생기는 때 가운데 먼저 오는 시점까지만 실험실에서 배양하게 하는 규칙이다. 사람에서는 14일 무렵 primitive streak이 생기며 gastrulation(낭배 형성)이 시작된다. 이 규칙은 ISSCR 같은 일부 지침이 채택하고 영국(1990년부터) 같은 몇몇 나라가 법으로 정한 것이어서 나라마다 규제가 다르다. ISSCR 2021 지침은 14일을 넘는 배아 배양을 금지 항목에서 빼고 학계와 규제 기관이 이끄는 사회적 논의를 거친 뒤 사안별 심사를 받게 했다(Lovell-Badge et al. 2021). 오가노이드는 법적으로 배아가 아니지만 인간의 신경 조직을 배양한다는 점에서 비슷한 윤리적 고려가 필요하다. 같은 지침은 중추신경계 오가노이드를 따로 심사해야 하는지 논의한 끝에 모든 오가노이드 연구를 특별 심사가 필요 없는 범주에 두고 과학이 발전하면 다시 검토하기로 했다(Lovell-Badge et al. 2021). 인간 stem cell을 출생한 동물에 옮기는 실험도 같은 범주에 들어간다. 인간 세포를 넣은 동물 배아를 자궁에 옮기는 실험은 특별 심사를 받는다. 이런 동물의 중추신경계에 인간 세포가 많이 기여할 수 있으면 단계마다 심사를 받으며 신중하게 진행하라고 지침은 권고한다(Lovell-Badge et al. 2021). 인간 뇌 발달을 이해하려면 오가노이드 같은 도구가 필요하므로 윤리적 고려를 연구의 한 부분으로 함께 다루어야 한다.

---

References

Amin, N. D., Kelley, K. W., Kaganovsky, K., Onesto, M., Hao, J., Miura, Y., ... Pașca, S. P. (2024). Generating human neural diversity with a multiplexed morphogen screen in organoids. *Cell Stem Cell*, 31(12), 1831–1846.e9. doi:10.1016/j.stem.2024.10.016

Azevedo, F. A. C., Carvalho, L. R. B., Grinberg, L. T., Farfel, J. M., Ferretti, R. E. L., Leite, R. E. P., ... Herculano-Houzel, S. (2009). Equal numbers of neuronal and nonneuronal cells make the human brain an isometrically scaled-up primate brain. *Journal of Comparative Neurology*, 513(5), 532–541. doi:10.1002/cne.21974

Cakir, B., Xiang, Y., Tanaka, Y., Kural, M. H., Parent, M., Kang, Y.-J., ... Park, I.-H. (2019). Engineering of human brain organoids with a functional vascular-like system. *Nature Methods*, 16(11), 1169–1175. doi:10.1038/s41592-019-0586-5

Cui, H., Wang, C., Maan, H., Pang, K., Luo, F., Duan, N., & Wang, B. (2024). scGPT: toward building a foundation model for single-cell multi-omics using generative AI. *Nature Methods*, 21(8), 1470–1480. doi:10.1038/s41592-024-02201-0

Fleck, J. S., Jansen, S. M. J., Wollny, D., Zenk, F., Seimiya, M., Jain, A., ... Treutlein, B. (2023). Inferring and perturbing cell fate regulomes in human brain organoids. *Nature*, 621(7978), 365–372. doi:10.1038/s41586-022-05279-8

Giandomenico, S. L., Mierau, S. B., Gibbons, G. M., Wenger, L. M. D., Masullo, L., Sit, T., ... Lancaster, M. A. (2019). Cerebral organoids at the air–liquid interface generate diverse nerve tracts with functional output. *Nature Neuroscience*, 22(4), 669–679. doi:10.1038/s41593-019-0350-2

Gordon, A., Yoon, S.-J., Tran, S. S., Makinson, C. D., Park, J. Y., Andersen, J., ... Geschwind, D. H. (2021). Long-term maturation of human cortical organoids matches key early postnatal transitions. *Nature Neuroscience*, 24(3), 331–342. doi:10.1038/s41593-021-00802-y

Grass, T., Dokuzluoglu, Z., Buchner, F., Rosignol, I., Thomas, J., Caldarelli, A., ... Rodriguez-Muela, N. (2024). Isogenic patient-derived organoids reveal early neurodevelopmental defects in spinal muscular atrophy initiation. *Cell Reports Medicine*, 5(8), 101659. doi:10.1016/j.xcrm.2024.101659

He, Z., Dony, L., Fleck, J. S., Szałata, A., Li, K. X., Slišković, I., ... Treutlein, B. (2024). An integrated transcriptomic cell atlas of human neural organoids. *Nature*, 635(8039), 690–698. doi:10.1038/s41586-024-08172-8

Heinricher, M. M., Tavares, I., Leith, J. L., & Lumb, B. M. (2009). Descending control of nociception: Specificity, recruitment and plasticity. *Brain Research Reviews*, 60(1), 214–225. doi:10.1016/j.brainresrev.2008.12.009

Jin, M., Ma, Z., Zhang, H., Dang, R., Papetti, A. V., Stillitano, A. C., ... Jiang, P. (2026). Chimeric brain models to study human glial-neuronal and macroglial-microglial interactions. *Cell Reports*, 45(1), 116794. doi:10.1016/j.celrep.2025.116794

Kedzierska, K. Z., Crawford, L., Amini, A. P., & Lu, A. X. (2025). Zero-shot evaluation reveals limitations of single-cell foundation models. *Genome Biology*, 26(1), 101. doi:10.1186/s13059-025-03574-x

Kim, J.-I., Imaizumi, K., Jurjuț, O., Kelley, K. W., Wang, D., Thete, M. V., ... Pașca, S. P. (2025). Human assembloid model of the ascending neural sensory pathway. *Nature*, 642(8066), 143–153. doi:10.1038/s41586-025-08808-3

Lancaster, M. A., Renner, M., Martin, C.-A., Wenzel, D., Bicknell, L. S., Hurles, M. E., ... Knoblich, J. A. (2013). Cerebral organoids model human brain development and microcephaly. *Nature*, 501(7467), 373–379. doi:10.1038/nature12517

Linaro, D., Vermaercke, B., Iwata, R., Ramaswamy, A., Libé-Philippot, B., Boubakar, L., ... Vanderhaeghen, P. (2019). Xenotransplanted human cortical neurons reveal species-specific development and functional integration into mouse visual circuits. *Neuron*, 104(5), 972–986.e6. doi:10.1016/j.neuron.2019.10.002

Livrizzi, G., Chang-Weinberg, J., Johnson, D. A., Lubejko, S. T., Liao, J., Kimmey, B. A., ... Banghart, M. R. (2026). Top-down control of the descending pain modulatory system drives multimodal placebo analgesia. *Neuron*, 114. doi:10.1016/j.neuron.2026.03.025

Lovell-Badge, R., Anthony, E., Barker, R. A., Bubela, T., Brivanlou, A. H., Carpenter, M., ... Zhai, X. (2021). ISSCR Guidelines for Stem Cell Research and Clinical Translation: The 2021 update. *Stem Cell Reports*, 16(6), 1398–1408. doi:10.1016/j.stemcr.2021.05.012

Mansour, A. A., Gonçalves, J. T., Bloyd, C. W., Li, H., Fernandes, S., Quang, D., ... Gage, F. H. (2018). An in vivo model of functional and vascularized human brain organoids. *Nature Biotechnology*, 36(5), 432–441. doi:10.1038/nbt.4127

Ormel, P. R., Vieira de Sá, R., van Bodegraven, E. J., Karst, H., Harschnitz, O., Sneeboer, M. A. M., ... Pasterkamp, R. J. (2018). Microglia innately develop within cerebral organoids. *Nature Communications*, 9(1), 4167. doi:10.1038/s41467-018-06684-2

Park, D. S., Kozaki, T., Tiwari, S. K., Moreira, M., Khalilnezhad, A., Torta, F., ... Ginhoux, F. (2023). iPS-cell-derived microglia promote brain organoid maturation via cholesterol transfer. *Nature*, 623(7986), 397–405. doi:10.1038/s41586-023-06713-1

Popova, G., Soliman, S. S., Kim, C. N., Keefe, M. G., Hennick, K. M., Jain, S., ... Nowakowski, T. J. (2021). Human microglia states are conserved across experimental models and regulate neural stem cell responses in chimeric organoids. *Cell Stem Cell*, 28(12), 2153–2166.e6. doi:10.1016/j.stem.2021.08.015

Qian, X., Nguyen, H. N., Song, M. M., Hadiono, C., Ogden, S. C., Hammack, C., ... Ming, G.-l. (2016). Brain-region-specific organoids using mini-bioreactors for modeling ZIKV exposure. *Cell*, 165(5), 1238–1254. doi:10.1016/j.cell.2016.04.032

Qian, X., Su, Y., Adam, C. D., Deutschmann, A. U., Pather, S. R., Goldberg, E. M., ... Ming, G.-l. (2020). Sliced human cortical organoids for modeling distinct cortical layer formation. *Cell Stem Cell*, 26(5), 766–781.e9. doi:10.1016/j.stem.2020.02.002

Quadrato, G., Nguyen, T., Macosko, E. Z., Sherwood, J. L., Yang, S. M., Berger, D. R., ... Arlotta, P. (2017). Cell diversity and network dynamics in photosensitive human brain organoids. *Nature*, 545(7652), 48–53. doi:10.1038/nature22047

Renner, H., Grabos, M., Becker, K. J., Kagermeier, T. E., Wu, J., Otto, M., ... Bruder, J. M. (2020). A fully automated high-throughput workflow for 3D-based chemical screening in human midbrain organoids. *eLife*, 9, e52904. doi:10.7554/eLife.52904

Revah, O., Gore, F., Kelley, K. W., Andersen, J., Sakai, N., Chen, X., ... Pașca, S. P. (2022). Maturation and circuit integration of transplanted human cortical organoids. *Nature*, 610(7931), 319–326. doi:10.1038/s41586-022-05277-w

Sanchís-Calleja, F., Azbukina, N., Jain, A., He, Z., Okamoto, R., Rusimbi, C., ... Treutlein, B. (2025). Systematic scRNA-seq screens profile neural organoid response to morphogens. *Nature Methods*, 23(2), 465–478. doi:10.1038/s41592-025-02927-5

Sawai, T., Sakaguchi, H., Thomas, E., Takahashi, J., & Fujita, M. (2019). The ethics of cerebral organoid research: Being conscious of consciousness. *Stem Cell Reports*, 13(3), 440–447. doi:10.1016/j.stemcr.2019.08.003

Schafer, S. T., Mansour, A. A., Schlachetzki, J. C. M., Pena, M., Ghassemzadeh, S., Mitchell, L., ... Gage, F. H. (2023). An in vivo neuroimmune organoid model to study human microglia phenotypes. *Cell*, 186(10), 2111–2126.e20. doi:10.1016/j.cell.2023.04.022

Theodoris, C. V., Xiao, L., Chopra, A., Chaffin, M. D., Al Sayed, Z. R., Hill, M. C., ... Ellinor, P. T. (2023). Transfer learning enables predictions in network biology. *Nature*, 618(7965), 616–624. doi:10.1038/s41586-023-06139-9

Trujillo, C. A., Gao, R., Negraes, P. D., Gu, J., Buchanan, J., Preissl, S., ... Muotri, A. R. (2019). Complex oscillatory waves emerging from cortical organoids model early human brain network development. *Cell Stem Cell*, 25(4), 558–569.e7. doi:10.1016/j.stem.2019.08.002

Xu, R., Li, X., Boreland, A. J., Posyton, A., Kwan, K., Hart, R. P., & Jiang, P. (2020). Human iPSC-derived mature microglia retain their identity and functionally integrate in the chimeric mouse brain. *Nature Communications*, 11(1), 1577. doi:10.1038/s41467-020-15411-9

Zafeiriou, M.-P., Bao, G., Hudson, J., Halder, R., Blenkle, A., Schreiber, M.-K., ... Zimmermann, W.-H. (2020). Developmental GABA polarity switch and neuronal plasticity in Bioengineered Neuronal Organoids. *Nature Communications*, 11(1), 3791. doi:10.1038/s41467-020-17521-w


---

> **주요 용어 안내**
>
> **Vascularized organoid(혈관화 오가노이드)**: 혈관 세포를 포함하도록 만들어진 오가노이드. 실제 뇌에서는 혈관이 산소와 영양분을 공급하므로 이를 재현하려는 시도가 이어지고 있으며 transcription factor ETV2를 발현시켜 혈관 유사 구조를 만든 예가 있다(Cakir et al. 2019).
>
> **Xenotransplantation(이종 이식)**: 인간 세포나 오가노이드를 다른 종 동물의 뇌에 이식하는 기법. 이 장의 키메라 뇌는 흩어진 progenitor를 이식했다. 이식된 인간 뉴런이 숙주의 신경 회로에 통합되어 기능하는지를 관찰할 수 있으며 마우스 피질에 이식한 인간 피질 뉴런이 인간의 느린 성숙 일정을 그대로 따른 결과는 인간 뉴런의 neoteny(유형성숙)가 뉴런 자체의 성질임을 시사했다(Linaro et al. 2019, 22장).
