# Chapter 8. 멀티오믹스와 epigenome

대뇌 피질의 excitatory neuron(흥분성 뉴런)과 척수의 motor neuron(운동 뉴런)은 유전체가 같지만 유전자 발현 프로파일이 서로 완전히 다르다. 이 차이가 어디에서 오는지 알려면 transcriptome(전사체)을 조절하는 epigenome(후성유전체)을 살펴야 한다. Epigenome은 DNA 서열 자체를 바꾸지 않으면서 유전자 발현을 조절하는 화학적 변형과 구조를 통틀어 이르는 말이다. DNA methylation(DNA 메틸화), histone modification(히스톤 변형), chromatin accessibility(크로마틴 접근성), 3D genome 구조(3차원 유전체 구조)가 모두 여기에 해당한다. 이런 변형과 구조는 책에 붙인 포스트잇이나 형광펜으로 친 줄처럼 어느 부분을 읽고 어느 부분을 넘길지 세포에 알려준다. 단일 세포 transcriptomics는 뇌 세포들의 유전자 발현 패턴을 밝혀냈고 단일 세포 epigenomics는 그 패턴이 왜, 어떻게 유지되는지를 알아보는 데 쓰인다. Transcriptome에서는 지금 어떤 유전자가 얼마나 발현되는지를 읽는다. Epigenome에서는 유전자를 켜고 끄는 서열이 어디에 있으며 앞으로 어떤 유전자가 켜질 수 있는지를 읽는다.

그림 8-1은 가상의 유전자 하나를 두 세포에서 비교한다. 여기에 나오는 promoter(프로모터)는 유전자의 전사가 시작되는 곳에 붙어 있는 DNA이고 enhancer(인핸서)는 떨어진 곳에서 그 유전자의 발현을 높이는 DNA다. 유전자가 켜진 excitatory neuron에서는 enhancer와 promoter에 methylation이 거의 없고 두 자리의 chromatin이 열려 있으며 멀리 떨어진 enhancer가 3차원 공간에서 promoter에 다가와 있다. 같은 유전자가 꺼진 astrocyte(성상세포)에서는 두 자리에 methylation이 있고 chromatin이 닫혀 있다. Epigenome을 단일 세포 수준에서 측정하기는 transcriptome을 측정하기보다 훨씬 어렵다. 발현되는 유전자의 mRNA는 한 세포에 여러 복사본이 있지만 DNA는 유전자마다 두 복사본밖에 없다. 그래서 신호가 훨씬 약하고 기술적 요건도 훨씬 까다롭다. 뇌의 단일 세포 methylation 지도는 2017년에 인간과 마우스의 대뇌 피질에서 먼저 만들어졌다(Luo et al. 2017). 2023년을 전후하여 발표된 논문들은 그 범위를 뇌 전역과 발달 과정으로 넓혔다.

![그림 8-1. 한 유전자 자리에서 겹치는 네 가지 정보](../assets/figures/chapter8_figure1_v2.png)

**그림 8-1. 한 유전자 자리에서 겹치는 네 가지 정보.** (a) 유전자가 켜진 excitatory neuron. Enhancer와 promoter의 CpG에 methyl group(메틸기)이 없고(흰 원) nucleosome(뉴클레오솜)이 비켜난 두 자리가 loop(고리)를 이루어 가까워졌으며 enhancer에는 transcription factor(전사인자)가 붙고 promoter에서는 RNA polymerase II가 RNA를 만든다. RNA의 3′ 끝은 RNA polymerase II 안에 있고 먼저 만들어진 5′ 끝의 cap(옅은 파란 원)은 바깥쪽에 있다. Loop에 있는 다른 CpG에는 methyl group이 붙어 있다(주황 원). (b) 같은 유전자가 꺼진 astrocyte. 두 자리의 CpG에도 methyl group이 붙어 있고 nucleosome이 촘촘하다. DNA가 꺾인 곳은 지면에 맞춘 것이며 contact(접촉)가 아니다. (c) 두 세포에서 이 자리를 측정했을 때 얻는 신호. 위에서부터 CpG methylation, chromatin accessibility, 3D contact, RNA다. Gene body(유전자 몸통)의 CpG는 그리지 않았다. 가상의 예.

# DNA methylation과 세포 유형 구분

DNA methylation은 epigenetic 조절 가운데 가장 오래, 가장 많이 연구된 형태다. DNA의 cytosine(사이토신) 염기에 methyl group(-CH3)이 붙는 변형이며 그 결과 생긴 염기를 methylcytosine(메틸사이토신, mC)이라고 한다. 포유류에서 DNA methylation은 주로 CpG dinucleotide(CpG 다이뉴클레오타이드)에서 일어나는데 이를 CG methylation(mCG)이라고 한다. CpG dinucleotide란 DNA 서열에서 cytosine(C) 바로 다음에 guanine(구아닌, G)이 오는 자리를 뜻하고 이런 자리가 촘촘히 모여 있는 영역을 CpG island(CpG 섬)라고 부른다. 유전자의 promoter에 있는 CpG island에 methyl group이 붙으면 그 유전자의 발현이 억제되고 붙지 않으면 발현이 가능해진다. 뇌의 뉴런에는 CpG가 아닌 자리에서 일어나는 non-CpG methylation(비CpG 메틸화, mCH, 여기서 H는 A, C, T를 의미한다)도 높은 수준으로 존재한다. Non-CpG methylation은 뉴런에서 특히 높고 뇌 발달 과정에서 점진적으로 증가하며 세포 유형에 따라 다른 패턴을 보인다. 뇌 전체에서 mCG와 mCH가 세포 유형마다 어떻게 다른지는 큰 규모의 단일 세포 지도가 나온 뒤에야 볼 수 있었다.

성인 뇌 전체를 다룬 단일 세포 methylation 지도는 남성 3명의 뇌에서 얻은 517,000개의 세포로 만들어졌다(Tian et al. 2023). 여기에는 두 가지 기술이 쓰였다. 단일 핵에서 DNA methylation 프로파일을 얻는 snmC-seq3는 46개 뇌 영역에 적용했고 DNA methylation과 3D genome 구조를 같은 핵에서 동시에 측정하는 snm3C-seq는 그중 17개 영역에 적용했다. Methylation 정보로 세포를 나누자 40개의 주요 유형과 그 아래 188개의 세부 유형이 나왔다. 같은 기증자의 뇌에서 얻은 transcriptome과 chromatin accessibility 데이터가 있어 다른 층과 비교할 수 있었다. 두 종류의 methylation은 모두 세포 유형에 따라 특이적인 패턴을 보였다. 전체적인 mCG 수준은 세포 유형에 따라 77.7%에서 85.5%까지 변했고 mCH는 0.8%에서 10.7%까지 훨씬 큰 차이를 보였다. Non-neuronal cell(비신경세포)과 granule cell(과립세포)은 mCG와 mCH가 모두 낮은 반면 피질의 inhibitory neuron(억제성 뉴런)은 mCG가 가장 높았다. 유전체의 특정 영역에서도 methylation 패턴이 세포 유형마다 달랐다.

세포 유형마다 methylation 패턴이 다르다면 유전체의 일부 자리만 읽어도 세포 유형을 알아낼 수 있다. Single-cell methylation barcode(단일 세포 메틸화 바코드, scMCode)는 세포 유형을 잘 구분하는 CpG 자리를 골라 그 자리들의 methylation 상태만으로 세포 유형을 예측하는 방법이다. 주민등록번호의 특정 자리만 보고도 생년월일과 성별을 알 수 있는 것과 같다. 세포 유형에 따른 methylation 양상이 비슷한 CpG끼리 묶은 뒤 800개 묶음, 약 12,000개의 CpG를 골랐고 예측 정확도는 약 93%였다. 전반적인 methylation 수준은 methylation을 유지하는 효소의 유전자인 [*DNMT1*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=DNMT1)의 발현과도 관련이 있었다. *DNMT1* 발현은 세포 유형별 mCG 수준과 양의 상관관계를 보였고(Pearson 상관계수 0.63) mCH와의 상관은 더 강했다(0.72). DNMT1은 mCH에 거의 영향을 주지 않는다고 알려져 있어 mCH와 상관이 나타난 이유는 아직 모른다. DNMT1이 methylation 수준을 정하는지도 상관만으로는 알 수 없다. 인간과 마우스를 비교하면 세포 유형은 대부분 두 종에 보존되어 있었다. 세포 유형에 따라 methylation이 다른 differentially methylated region(차등 메틸화 영역, DMR)은 보존된 비율이 더 낮았다. 어떤 세포 유형에서 methylation이 특히 낮은 영역(hypo-DMR) 가운데 상대 종에 대응 서열이 있는 것은 세포 유형에 따라 40~60%였고 그 절반가량만 상대 종에서도 hypo-DMR이었다. 유전체 전체의 mCG와 mCH는 대응하는 세포 유형끼리 비교했을 때 인간이 마우스보다 높았다.

# Chromatin accessibility 아틀라스와 네 층의 측정 원리

DNA methylation은 비교적 오래 유지되는 변형이고 chromatin accessibility는 세포의 현재 상태를 더 가깝게 보여준다. Chromatin의 기본 단위는 DNA가 histone 단백질 둘레를 감은 nucleosome이다. 어떤 부분은 nucleosome이 빽빽하게 모인 closed chromatin(폐쇄 크로마틴)이고 어떤 부분은 nucleosome이 비켜나 DNA가 드러난 open chromatin(개방 크로마틴)이다. Transcription factor 대부분은 DNA가 드러난 자리에 더 쉽게 결합한다. 그래서 어떤 유전체 영역이 열려 있는지를 보면 그 세포에서 어떤 조절 서열이 쓰이고 있거나 쓰일 준비가 되었는지를 짐작할 수 있다. ATAC-seq(Assay for Transposase-Accessible Chromatin with sequencing)는 open chromatin을 유전체 전체에서 측정하는 방법으로 단일 핵 수준으로 적용한 것이 snATAC-seq다. Tn5 transposase(트랜스포사제)라는 효소는 주로 open chromatin에 접근하여 그 자리에 시퀀싱 adapter(어댑터)를 삽입한다. Nucleosome이 촘촘한 자리에는 효소가 접근하기 어렵다. 따라서 adapter가 삽입된 자리를 읽어 모으면 어디가 열려 있었는지를 알 수 있다.

성인 3명의 42개 뇌 영역에서 얻은 110만 개 세포를 snATAC-seq로 분석하자 107개의 세포 유형과 544,735개의 candidate cis-regulatory element(후보 시스 조절 요소, cCRE)를 담은 인간 뇌 아틀라스가 나왔다(Li et al. 2023). Cis-regulatory element(CRE)란 같은 염색체 위에 있는 유전자의 발현을 조절하는 DNA 서열로 유전자를 켤지 끌지, 얼마나 켤지를 정하는 스위치에 해당한다. 이 후보들의 47%는 ENCODE 데이터베이스에 없던 새로운 후보였다. 약 3분의 1은 마우스 뇌에도 서열이 보존되어 있고 그 자리의 chromatin도 열려 있어 포유류 뇌에 공통된 기능을 맡을 가능성이 있다. Chromatin accessibility와 transcriptome을 통합하자 114,877개의 추정 enhancer가 13,094개의 유전자와 연결되었다. 연결된 enhancer와 promoter 사이의 거리는 중앙값이 약 17만 6천 염기쌍이었다. 이 연결은 accessibility와 발현의 상관에서 추정한 것이므로 enhancer 하나하나가 실제로 그 유전자를 조절하는지는 실험으로 확인할 대상이다. 데이터는 CATlas(catlas.org)라는 공개 웹 포털에서 볼 수 있다.

지금까지 나온 기술은 각각 다른 분자 반응으로 다른 층을 읽는다(그림 8-2). Bisulfite(비스설파이트)는 methyl group이 없는 C만 U로 바꾸므로 시퀀싱에서 C로 남은 자리가 methyl group이 붙은 자리다. Tn5는 open chromatin에 adapter를 넣고 proximity ligation(근접 결찰)은 공간에서 가까이 있던 두 DNA 조각을 이어 붙이며 reverse transcription(역전사)은 RNA를 cDNA로 옮긴다. Bisulfite 변환과 reverse transcription에 M.CviPI 효소 처리를 더한 snmCAT-seq(single-nucleus methylcytosine, chromatin accessibility, and transcriptome sequencing)는 DNA methylation, chromatin accessibility, transcriptome을 한 핵에서 동시에 측정한다(Luo et al. 2022). M.CviPI는 드러난 DNA의 GpC 자리에 methyl group을 붙이므로 이 표시를 읽으면 open chromatin의 위치를 알 수 있다. 이 데이터에 다른 methylation, 3D 구조, snATAC-seq 데이터를 더하자 인간 frontal cortex(전두 피질)의 63개 세포 집단을 네 층의 정보로 정리할 수 있었다. 층끼리 비교하면 세포 집단은 대체로 맞아떨어졌지만 methylation으로 아주 잘게 나눈 집단 가운데 일부는 transcriptome에서 구분되지 않았다. 유전자마다 mCH와 발현의 관계도 달라서 methylation이 높을수록 발현이 낮은 유전자가 있는가 하면 아무 상관이 없는 유전자도 있었다. 그래서 한 층만 보고 다른 층의 상태를 단정하기는 어렵다.

![그림 8-2. 네 가지 층을 읽는 분자 반응](../assets/figures/chapter8_figure2.png)

**그림 8-2. 네 가지 층을 읽는 분자 반응.** (a) DNA methylation. Bisulfite는 methyl group이 없는 C를 U로 바꾸고 methyl group이 붙은 C는 그대로 둔다. U는 시퀀싱에서 T로 읽힌다. 왼쪽 mC는 CpC(mCH), 오른쪽 mC는 CpG(mCG) 자리다. (b) Chromatin accessibility. Tn5가 nucleosome 사이의 열린 DNA를 자르고 adapter를 붙인다. (c) 3D contact. 가까이 있던 두 DNA 조각을 고정하고 자른 뒤 이어 붙인다. 이어 붙은 조각은 bisulfite 변환을 거치므로 methylation도 함께 읽는다. (d) RNA. Reverse transcriptase(역전사 효소)가 RNA를 cDNA로 옮긴다. 개념 도식.

# 전사에 앞서는 chromatin의 열림

Epigenome과 transcriptome 사이에는 두 방향의 인과관계가 가능하다. Chromatin이 열려서 유전자가 켜질 수도 있고 유전자가 켜져서 chromatin이 열릴 수도 있다. 앞의 경우라면 chromatin 상태를 조작하여 cell fate(세포 운명)를 바꿀 수 있다. 뒤의 경우라면 transcription factor를 먼저 바꿔야 한다. 그래서 세포를 원하는 유형으로 바꾸려는 재생 의학에서는 답에 따라 치료 전략이 달라질 수 있다. 예를 들어 피부 세포를 뉴런으로 바꾸려면 chromatin을 먼저 뉴런처럼 재구성해야 하는지, 뉴런의 transcription factor를 넣으면 chromatin이 따라 바뀌는지를 알아야 한다. 두 방향은 함께 성립할 수도 있다. 한 transcription factor가 다른 유전자의 regulatory region(조절 영역)을 열고 그 유전자가 뒤이어 켜지는 연쇄가 가능하기 때문이다. 순서를 확인하려면 chromatin accessibility와 transcriptome을 같은 세포에서 재야 한다.

태아에서 성인까지 6개 발달 시기의 대뇌 피질에서 얻은 45,549개 핵에서는 유전자 발현(snRNA-seq)과 chromatin accessibility(snATAC-seq)를 동시에 측정했다(Zhu et al. 2023). 두 가지를 같은 핵에서 측정했기 때문에 둘의 관계를 직접 비교할 수 있었다. 세포들은 progenitor(전구세포)부터 뉴런까지의 pseudotime(의사시간)을 따라 배열되었다. Pseudotime이란 단일 세포 데이터에서 세포들을 분화 정도에 따라 순서대로 늘어놓아 얻은 가상의 시간 축이다. Regulatory region이 다섯 곳 이상 연결된 유전자 55개를 골라 비교하자 46개에서 regulatory region의 accessibility가 유전자 발현보다 앞섰다. 앞으로 유전자를 켤 세포에서 그 유전자의 regulatory region이 먼저 열리고 그다음에 유전자가 켜졌다. Excitatory neuron이 만들어지는 경로에서는 transcription factor인 [NEUROD1](https://www.genecards.org/cgi-bin/carddisp.pl?gene=NEUROD1)의 활성이 가장 먼저 오르고 [*CUX2*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=CUX2) regulatory region의 accessibility가 뒤를 이었으며 *CUX2*의 발현이 마지막에 올랐다(그림 8-3). 그 뒤 NEUROD1의 활성이 낮아지자 *CUX2* 발현이 늘어나는 속도도 함께 느려졌다.

![그림 8-3. Excitatory neuron 분화에서 transcription factor 활성, chromatin accessibility, 발현이 오르는 순서](../assets/figures/chapter8_figure3_v2.png)

**그림 8-3. Excitatory neuron 분화에서 transcription factor 활성, chromatin accessibility, 발현이 오르는 순서.** (a) Radial glia(방사 글리아)에서 excitatory neuron으로 가는 동안 *CUX2* 자리에서 일어나는 일. 세 상태는 순서만 나타내며 위의 세포와 일대일로 맞지는 않는다. 회색 원통은 nucleosome이고 청록색 막대는 열린 regulatory region이다. Pol II는 RNA polymerase II이고 RNA 바깥쪽 끝의 옅은 파란 원은 5′ cap이다. 여러 regulatory region 가운데 하나만 그렸고 NEUROD1이 붙으면서 nucleosome이 비켜나는 모습은 추정이다. (b) Excitatory neuron lineage 가운데 이른 태아기에 해당하는 단계(원 논문의 km2 단계)의 처음부터 끝까지 pseudotime에 따른 NEUROD1 motif(모티프) 활성, *CUX2* regulatory region들의 accessibility 합, *CUX2* RNA. 점은 각 곡선이 자기 최댓값의 절반에 처음 이른 때이고 옅은 청록색은 accessibility가 RNA보다 앞선 간격이다. 값은 원 그림에서 읽은 근사치다. 세로축은 원 논문이 최솟값과 최댓값으로 정규화한 값이며 *CUX2*의 두 곡선은 여기 그린 구간에서 1에 이르지 않는다. 원 그림에 있는 *NEUROD1* RNA 곡선은 오르는 구간에서 motif 활성과 거의 겹쳐 뺐다. (c) Neural progenitor cell(신경 전구세포, NPC)에서 CRISPR interference(CRISPR 간섭, CRISPRi)로 *NEUROD1*을 억제한 세포와 대조 guide RNA(gRNA)를 넣은 세포(Control)를 2주 동안 분화시킨 뒤 *CUX2* RNA가 검출된 핵의 비율. 그려 넣은 핵 25개는 비율만 보이며 n은 실제로 분석한 세포의 수다. (Zhu et al. 2023의 Figure 3과 Figure 4를 바탕으로 다시 그림)

<iframe src="../assets/animations/pseudotime-lag.html" title="한 번씩 측정한 핵 24개를 pseudotime 순서로 놓아 regulatory region이 열리는 때와 RNA가 늘어나는 때의 차이를 찾는 과정" loading="lazy" style="display:block;width:100%;height:579px;margin:1.5em 0 1em;border:0">

![한 번씩 측정한 핵 24개를 pseudotime 순서로 놓으면 열린 regulatory region이 먼저 늘고 RNA가 뒤따른다](../assets/animations/pseudotime-lag.png)

</iframe>

위 장면은 regulatory region의 열림이 RNA보다 앞선다는 것을 알아내는 과정을 보여준다. 핵은 한 번 측정하면 없어지므로 핵 하나에서는 앞뒤를 볼 수 없다. 서로 다른 단계에 있던 핵 여러 개를 한 번씩 측정하고 여러 유전자의 RNA로 pseudotime 순서를 정하면 regulatory region이 열리는 때와 RNA가 늘어나는 때의 차이가 나타난다. 세로줄 하나가 핵 하나이며 초록 네모는 열린 regulatory region의 수, 파란 점은 RNA의 수다. 선은 이웃한 핵들의 평균이고 선 위의 큰 점은 최댓값의 절반에 처음 이른 자리다. 옅은 청록색은 두 큰 점 사이의 간격이고 노란 테두리는 위에 그린 핵의 자리다. 장면에서는 다른 유전자 여섯 개만으로 순서를 정했다. 값은 모의 데이터이며 regulatory region이 먼저 열리는 유전자의 예다. 실제 자료에서는 앞에서 본 것처럼 유전자 55개 가운데 46개에서 regulatory region의 accessibility가 발현보다 앞섰다.

Pseudotime으로는 순서만 알 수 있으므로 원인은 따로 시험해야 한다. NEUROD1의 활성도 이 transcription factor가 결합하는 서열이 얼마나 열려 있는지에서 추정한 값이다. 그래서 배양한 NPC에서 *NEUROD1*을 억제하는 실험을 더했다. 2주 동안 분화시킨 뒤 비교하자 대조 gRNA를 넣은 세포에서는 *CUX2* RNA가 검출된 핵이 44%였다. *NEUROD1*을 억제한 세포에서는 0%였다. NEUROD1은 *CUX2*의 전사가 이어지는 데 필요했다. 다만 *NEUROD1*을 억제하면 *CUX2* regulatory region의 열림 말고 다른 것도 함께 바뀔 수 있으므로 열림 자체가 발현을 일으키는지는 이 결과만으로 알 수 없다. 앞의 유전자 46개처럼 regulatory region이 발현보다 먼저 열리는 경우 chromatin accessibility 패턴에는 세포의 현재 상태와 함께 다음에 켜질 유전자에 대한 정보도 담겨 있다.

# 발달 중 3D genome 구조의 변화

DNA 서열은 일직선이지만 세포핵 안에서 DNA는 3차원 공간에 복잡하게 접혀 있다. 인간 세포 하나의 DNA를 꺼내 일자로 펼치면 약 2미터이고 이 긴 DNA가 직경 6마이크로미터(0.006mm)짜리 핵 안에 빽빽하게 들어가 있다. 멀리 떨어진 두 유전체 영역이 3차원 공간에서 가까워지면 enhancer가 먼 거리에 있는 promoter와 상호작용하여 유전자를 조절할 수 있다. Topologically associating domain(위상학적 연관 도메인, TAD)은 그 안에서 DNA 상호작용이 더 자주 일어나는 유전체의 단위 영역이다. 더 큰 규모에서는 유전체를 활성 chromatin이 모인 A compartment(A 구획)와 비활성 chromatin이 모인 B compartment(B 구획)로 나눈다. Contact의 거리도 세포마다 다르다. 뉴런에는 200만 염기쌍보다 가까운 짧은 거리의 contact가 많고 글리아와 뇌 밖의 조직에는 먼 거리의 contact가 많다(Heffel et al. 2024). 이런 구조가 발달 과정에서 어떻게 변하는지를 보려면 접힘과 세포 유형을 한 세포에서 함께 알아내야 한다.

인간 prefrontal cortex(전전두 피질)와 hippocampus(해마)에서는 임신 중기부터 성인까지 53,000개 이상의 핵을 snm3C-seq3로 분석해 DNA methylation과 3D genome 구조를 동시에 측정했다(Heffel et al. 2024). DNA methylation과 3D genome 구조는 바뀌는 시기가 서로 어긋났다. 차이는 radial glia가 astrocyte로 바뀌는 과정에서 잘 드러난다(그림 8-4). 3D contact는 임신 중기의 radial glia에서 이미 빠르게 바뀌고 그 변화는 임신 후기에 대부분 끝난다. CG methylation은 임신 후기부터 성인기까지 오랫동안 변한다. 다른 세포 유형에서도 두 층의 시기는 대부분 어긋났고 어긋나는 양상은 세포 유형마다 달랐다. 뉴런에 쌓이는 mCH도 뇌 영역에 따라 시기가 달라서 hippocampus의 뉴런이 prefrontal cortex의 뉴런보다 먼저 mCH를 쌓았다. Excitatory neuron은 prefrontal cortex와 hippocampus 사이에서 뚜렷한 지역 차이를 보인 반면 inhibitory neuron과 non-neuronal cell은 두 영역 사이에서 더 비슷했다.

![그림 8-4. Radial glia에서 astrocyte로 가는 동안 3D contact와 CG methylation이 바뀌는 시기](../assets/figures/chapter8_figure4_v2.png)

**그림 8-4. Radial glia에서 astrocyte로 가는 동안 3D contact와 CG methylation이 바뀌는 시기.** (a) 임신 중기의 두 radial glia와 임신 후기, 영아기, 성인기의 astrocyte. GW는 임신 주수다. 뇌의 크기는 나이에 따른 차이를 대략 보이며 축의 간격은 실제 시간에 비례하지 않는다. RG-1은 뉴런을 만드는 쪽, RG-2는 astrocyte의 progenitor로 추정되는 쪽이다. (b) 층마다 따로 계산한 pseudotime. 0은 radial glia, 1은 성숙한 astrocyte에 가까운 상태이며 점은 원 그림의 중앙값 표시에서 읽은 근사치다. 회색은 두 층의 차이다. (c) 짧은 거리(200만 염기쌍, 2 Mb 미만)의 contact가 많은 뉴런과 먼 거리의 contact가 많은 글리아의 핵. (Heffel et al. 2024의 Figure 2와 Figure 3을 바탕으로 다시 그림)

한 세포에서 네 층은 서로 다른 정보를 준다. DNA methylation은 세포 유형마다 다르고 비교적 오래 안정적으로 유지된다. Chromatin accessibility는 지금 쓰이거나 쓰일 준비가 된 CRE를 짐작하게 하고 3D genome 구조는 어느 enhancer와 promoter가 가까이 있는지를 보여준다. Transcriptome은 이 상태들이 유전자 발현으로 나타난 결과다. 성인 뇌의 methylation 지도를 다른 층과 겹쳐 보면 세포 유형과 피질 영역, basal ganglia(기저핵)에 걸쳐 네 층의 변화가 대체로 같은 방향을 가리킨다(Tian et al. 2023). 어떤 유전자가 한 세포 유형에서 높이 발현되면 그 유전자 자리는 대체로 methylation이 낮고 chromatin이 열려 있으며 3D 공간에서 A compartment에 놓인다. 분화 중에는 층마다 바뀌는 시기가 달라서 regulatory region이 발현보다 먼저 열리고 methylation과 3D genome 구조도 서로 다른 때에 바뀐다. 유전체가 같은 세포들의 유전자 발현이 서로 다른 데에는 유전체의 어느 부분을 읽을지 정하는 epigenome의 차이가 작용한다.


**References**

Luo, C., Keown, C. L., Kurihara, L., Zhou, J., He, Y., Li, J., ... & Ecker, J. R. (2017). Single-cell methylomes identify neuronal subtypes and regulatory elements in mammalian cortex. *Science*, 357(6351), 600-604. doi:10.1126/science.aan3351

Tian, W., Zhou, J., Bartlett, A., Zeng, Q., Liu, H., Castanon, R. G., ... & Ecker, J. R. (2023). Single-cell DNA methylation and 3D genome architecture in the human brain. *Science*, 382(6667), eadf5357. doi:10.1126/science.adf5357

Li, Y. E., Preissl, S., Miller, M., Johnson, N. D., Wang, Z., Jiao, H., ... & Ren, B. (2023). A comparative atlas of single-cell chromatin accessibility in the human brain. *Science*, 382(6667), eadf7044. doi:10.1126/science.adf7044

Luo, C., Liu, H., Xie, F., Armand, E. J., Siletti, K., Bakken, T. E., ... & Ecker, J. R. (2022). Single nucleus multi-omics identifies human cortical cell regulatory genome diversity. *Cell Genomics*, 2(3), 100107. doi:10.1016/j.xgen.2022.100107

Zhu, K., Bendl, J., Rahman, S., Vicari, J. M., Coleman, C., Clarence, T., ... & Roussos, P. (2023). Multi-omic profiling of the developing human cerebral cortex at the single-cell level. *Science Advances*, 9(41), eadg3754. doi:10.1126/sciadv.adg3754

Heffel, M. G., Zhou, J., Zhang, Y., Lee, D.-S., Hou, K., Pastor-Alonso, O., ... & Luo, C. (2024). Temporally distinct 3D multi-omic dynamics in the developing human brain. *Nature*, 635(8038), 481-489. doi:10.1038/s41586-024-08030-7


---

> **주요 용어 안내**
>
> **Epigenome(후성유전체)**: DNA 서열 자체를 바꾸지 않으면서 유전자 발현을 조절하는 화학적 변형과 구조의 총체. DNA methylation, histone modification, chromatin accessibility, 3D genome 구조가 모두 포함된다.
>
> **DNA methylation(DNA 메틸화)**: DNA의 cytosine 염기에 methyl group(-CH3)이 붙는 화학적 변형. 유전자의 promoter나 enhancer에서 일어나면 대개 그 유전자의 발현이 낮다.
>
> **Chromatin accessibility(크로마틴 접근성)**: DNA가 nucleosome에 가려지지 않고 드러나 있는 정도. Chromatin이 열려 있으면 transcription factor가 접근하기 쉽고 닫혀 있으면 접근하기 어렵다. 단일 핵 수준에서는 snATAC-seq 등으로 측정한다.
>
> **Cis-regulatory element(시스 조절 요소, CRE)**: 같은 염색체 위에 있는 유전자의 발현을 조절하는 noncoding 서열. Enhancer, promoter 등이 포함된다. Open chromatin처럼 간접 증거로 찾아 아직 기능을 확인하지 않은 것은 candidate cis-regulatory element(cCRE)라고 부르며 인간 뇌에서 544,735개가 보고되었다.
>
> **3D genome 구조(3차원 유전체 구조)**: 세포핵 안에서 DNA가 접히는 방식. 멀리 떨어진 유전체 영역이 3차원 공간에서 가까이 위치하면 enhancer가 먼 거리의 유전자를 조절할 수 있게 된다.
