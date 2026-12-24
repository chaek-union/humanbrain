# Chapter 31. 오가노이드와 마우스 생체 뇌의 CRISPR 스크린

앞 장에서 우리는 Perturb-seq가 어떻게 한 번에 하나씩이라는 유전자 기능 연구의 오랜 한계를 깨뜨렸는지 살펴보았다. 그런데 Tian et al. (2021)이 유전체 전체 CRISPRi와 CRISPRa 스크린을 하고 그 가운데 CRISPRi 184개, CRISPRa 100개 유전자를 단일 세포 수준의 CROP-seq로 읽은 뉴런은 사람 iPSC에서 분화시켜 2차원 평판 배양(2D culture)으로 키운 뉴런이었다(30장). Ngn2 유도 뉴런 시스템은 균일하고 대규모 생산이 가능하다는 장점이 있지만 그 대가로 극도로 단순화된 세포 환경을 감수해야 했다. 실제 뇌에서 뉴런은 다른 세포들과 함께 산다. Astrocyte(성상세포)가 옆에서 영양을 공급하고 microglia(미세아교세포)가 감시하며 다른 뉴런들과 수많은 시냅스로 연결되어 끊임없는 전기 신호의 교환 속에 존재한다. 세포의 운명은 이런 맥락 속에서 결정된다. 특정 유전자를 교란했을 때 나타나는 효과도 세포가 처한 환경에 따라 전혀 다를 수 있다. 2차원 배양에서는 보이지 않지만 실제 발달하는 뇌 조직에서는 결정적인 효과를 내는 유전자 기능이 있을 것이다. 2023년의 사람 줄기세포 오가노이드와 어셈블로이드 스크린, 2026년의 마우스 생체 뇌 스크린이 이 한계를 넘어서려는 시도였다. 사람 세포의 2차원 배양은 균일성과 규모를 주고 사람 줄기세포에서 만든 오가노이드와 어셈블로이드는 인간 발달 조직의 맥락을 주며 마우스 생체 뇌는 혈관, 면역, 회로, 성숙한 조직 환경을 함께 보여준다. 연구자는 자신이 묻는 질문에 맞게 모델을 고르고 서로 다른 모델에서 나온 결과가 어디에서 겹치고 어디에서 갈라지는지를 비교해야 한다.


# CHOOSE와 오가노이드 안의 CRISPR 스크린

뇌 오가노이드(brain organoid)는 인간 줄기세포를 3차원으로 배양하여 실제 발달 중인 뇌와 유사한 구조를 만들어낸 조직이다. 2013년 Lancaster와 Knoblich가 cerebral organoid라는 배양법을 보고한 뒤로 뇌 오가노이드는 빠르게 신경발달 연구의 핵심 모델이 되었다(Lancaster et al. 2013, 만드는 법과 구조는 25장). 그러나 오가노이드에서 Perturb-seq를 수행하는 것은 2차원 배양에서보다 훨씬 어렵다. 오가노이드마다 표현형의 편차가 크고 한 번에 다룰 수 있는 양이 적기 때문이다. 앞선 오가노이드 CRISPR 스크린은 주로 gRNA 수를 세어 세포 증식을 재는 데 그쳤다. 2023년 Nature에 발표된 CHOOSE(CRISPR–human organoids–single-cell RNA sequencing) 시스템은 확인을 거친 gRNA 쌍, 유도형 Cas9, 단일 세포 전사체를 묶어 모자이크 오가노이드에서 pooled loss-of-function(LoF) 스크린을 한다(Li et al. 2023, pooled 스크린의 원리는 30장). 이 연구의 핵심 전략은 오가노이드가 만들어지기 전 단계, 즉 인간 배아줄기세포(hESC) 단계에서 CRISPR 교란을 도입하는 것이었다. Enhanced specificity SpCas9(eCas9)을 발현하는 hESC 주에 4-hydroxytamoxifen(4-OHT)으로 활성화되는 Cre 재조합효소(Cre recombinase)를 lentivirus로 넣었다. 이 설계에서 Cas9는 Cre가 작동할 때까지 loxP-stop 카세트에 막혀 있다가 4-OHT를 처리하면 비로소 발현된다. 이 연구는 배아체(embryoid body)가 5일째일 때 4-OHT를 넣어 신경 유도 직전에 eCas9을 켰다. 교란된 세포들은 오가노이드가 형성되는 과정에서 교란되지 않은 세포들과 함께 모자이크(mosaic) 오가노이드를 이루고 non-targeting gRNA를 가진 세포가 같은 조직 안의 대조군이 된다. 이중 gRNA 카세트는 한 유전자를 겨냥하는 sgRNA 두 개를 함께 실어 LoF allele을 효율적으로 만들도록 설계했고 편집 효율을 미리 확인한 쌍만 썼다. 다만 교란된 세포가 이형접합인지 동형접합인지는 알 수 없었다.

스크리닝 대상은 전사 조절(transcriptional regulation)과 연관된 36개의 고위험 자폐스펙트럼장애 유전자들이었다. 스크린은 4개월 된 오가노이드의 scRNA-seq로 세포 구성 변화(cell composition change)를 읽었다. 어떤 유전자를 교란했을 때 특정 세포 유형이 더 많아지거나 줄어드는가, 즉 세포 운명 결정(cell fate decision)에 어떤 영향을 미치는가를 분석한 것이다. 36개 가운데 세포 구성 변화가 가장 컸던 유전자 중 하나가 *ARID1B*였다. BAF 크로마틴 리모델링 복합체(BAF chromatin remodeling complex)의 소단위를 만드는 *ARID1B*는 자폐스펙트럼장애의 고위험 유전자 중 하나다(BAF의 크로마틴 기능은 19장). 이 유전자를 교란하면 등쪽 종뇌(telencephalon)에서는 intermediate progenitor cell(IPC)과 L5/6, L2/3 excitatory neuron이 줄고 세포 구성이 배쪽으로 치우쳤다. CHOOSE 오가노이드는 등쪽과 배쪽 종뇌의 세포를 모두 포함하므로 이런 치우침을 한 조직 안에서 잴 수 있었다. 배쪽에서는 배쪽 radial glia(v-RGC)가 늘고 이 세포가 early oligodendrocyte precursor cell(OPC, 희소돌기세포 전구세포)로 전환하는 확률이 높아졌다. 환자 iPSC로 만든 배쪽 오가노이드에서는 OLIG2 양성 세포와 DLX2 양성 interneuron 전구세포가 함께 늘었다. BAF 복합체 구성 유전자 세 개(*ARID1B*, *BCL11A*, *SMARCC2*)를 교란하면 모두 v-RGC가 늘어 BAF 복합체가 배쪽 종뇌 세포의 운명 결정에 관여함을 시사했다.


# 어셈블로이드의 interneuron 생성과 이주 스크린

오가노이드가 3차원 구조라는 점에서는 진일보했지만 단일 뇌 영역의 오가노이드는 여전히 실제 뇌의 중요한 특성 하나를 재현하지 못한다. 서로 다른 뇌 영역 사이의 세포 이주(migration)다. 대뇌 피질의 GABAergic interneuron은 주로 내측 신경절융기(MGE)를 비롯한 배쪽 전뇌(ventral forebrain)에서 태어나 멀리 있는 피질까지 긴 거리를 이주하여 excitatory neuron들 사이에 자리를 잡는다(이주 경로는 그림 6-4, 피질 안에서 태어나는 inhibitory neuron은 11장). 이 이주 과정에 문제가 생기면 흥분성/억제성 불균형(E/I imbalance)이 발생하고 이 불균형이 자폐스펙트럼장애를 비롯한 여러 신경발달장애와 연관된다는 가설이 있다(19장). 한 영역만 본뜬 오가노이드에서는 이 이주를 재현할 수 없다. 이주의 출발지와 도착지가 분리된 구조가 필요하다. 서로 다른 뇌 영역을 모방한 두 오가노이드를 붙인 어셈블로이드(assembloid)에서는 한쪽에서 만들어진 세포가 다른 쪽으로 이주하는 것을 볼 수 있다(원리는 26장). 2023년 Nature에 발표된 스탠퍼드 대학교 Pașca 연구실의 연구는 이 어셈블로이드에서 수백 개의 신경발달장애 유전자를 interneuron의 생성과 이주 단계에 함께 대응시킨 CRISPR 스크린이었다(Meng et al. 2023). 연구진은 human subpallial organoid(hSO, 배쪽 종뇌 오가노이드)와 human cortical organoid(hCO, 피질 오가노이드)를 붙인 human forebrain assembloid(hFA)를 사용했다. 이 hSO를 만든 iPSC 주에는 Cas9와 *Dlxi1/2b*::eGFP 리포터가 들어 있어 MGE에서 유래한 세포가 녹색 형광 단백질(GFP)을 낸다. 어셈블로이드가 형성되면 GFP 양성 세포들이 hSO에서 hCO로 이주하는 것을 시각적으로 추적할 수 있었다.

연구진은 총 611개의 자폐스펙트럼장애/신경발달장애 연관 유전자 목록을 작성하고 이 중 배쪽 전뇌의 interneuron 계통 세포나 사람 태아 신경절융기에서 발현되는 425개를 추려 스크리닝 대상으로 삼았다. 스크린은 두 단계로 나뉘었다. 첫 번째 interneuron 생성(interneuron generation) 스크린에서는 44일 된 hSO를 GFP 양성 세포와 음성 세포로 나눈 뒤 두 집단에서 유전자마다 sgRNA가 얼마나 많은지를 비교했다. 두 번째 interneuron 이주(interneuron migration) 스크린에서는 1,000개가 넘는 hFA에서 30일 동안 이주시킨 뒤 hFA를 hSO 쪽과 hCO 쪽으로 갈라 GFP 양성 세포를 골라내고 이주한 세포와 이주하지 않은 세포의 sgRNA 비율을 비교했다. 어떤 유전자는 interneuron 생성 자체를 줄이고 어떤 유전자는 interneuron은 정상적으로 만들어지지만 이주를 못 하게 한다. 두 가지는 표현형이 비슷해 보여도 전혀 다른 메커니즘이고 두 스크린을 분리해야만 구분할 수 있다. 생성 스크린에서는 13개, 이주 스크린에서는 33개의 후보 유전자가 확인되었다. 이주 스크린에서 가장 흥미로운 발견은 [*LNPK*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=LNPK)(Lunapark)였다. 이 유전자는 소포체(endoplasmic reticulum)의 형태를 유지하는 데 관여하는 단백질을 만들며 신경발달장애와의 연관성은 알려져 있었지만 정확히 어떤 메커니즘으로 관여하는지는 알려지지 않았다. 연구진이 이주 과정을 실시간으로 촬영해보니 interneuron이 이주할 때 핵(nucleus)이 앞으로 옮겨 가기 전에 소포체가 먼저 세포의 앞쪽 돌기로 이동하는 것이 관찰되었다. *LNPK*가 없으면 소포체가 앞쪽으로 먼저 가는 세포의 비율이 줄고 한 번에 도약하는 거리와 이동 속도도 줄었다. 이주하는 interneuron에서 중심체와 Golgi 장치가 핵보다 앞서 움직인다는 사실은 이미 알려져 있었지만 소포체의 역할은 이 425개 유전자 스크린에서 처음 드러났다.

세포 자율적(cell-autonomous) 효과란 유전자 교란의 결과가 그 유전자가 망가진 세포 자체에서만 나타나는 것을 말한다. 예를 들어 어떤 유전자가 망가진 interneuron은 스스로 이주하지 못하지만 바로 옆에 있는 정상 interneuron은 멀쩡하게 이주한다면 이 효과는 세포 자율적이다. 세포 비자율적(non-cell-autonomous) 효과는 어떤 세포의 유전자가 망가졌을 때 그 세포가 분비하는 신호 물질이나 표면 단백질의 변화를 통해 주변의 정상 세포까지 영향을 받는 경우다. 모자이크 조직에서는 교란된 세포와 교란되지 않은 세포가 같은 조직 안에 함께 존재하기 때문에 원리상 두 가지를 비교할 수 있다. 교란된 세포만 이상을 보이고 옆의 정상 세포는 멀쩡하다면 세포 자율적이고 정상 세포까지 함께 이상을 보인다면 세포 비자율적이다. 다만 Meng et al. (2023)의 스크린은 세포 비자율적 효과나 일부 sgRNA의 표적 외 효과에 따른 위양성과 위음성을 배제하지 못했고 비신경 세포를 거친 비자율적 효과도 잡지 못했다. 질환 유전자의 효과가 세포 자율적이라면 유전 변이를 가진 뉴런만 교정하면 되지만 비자율적이라면 그 뉴런이 보내는 잘못된 신호가 주변 회로 전체를 교란하고 있으므로 치료 전략이 근본적으로 달라져야 한다. 실제 신경 회로에서 유전 변이의 병리적 메커니즘을 이해하는 데 이 구분은 핵심적인 정보다.


# 마우스 생체 뇌의 Perturb-seq

오가노이드는 인간 세포라는 장점이 있지만 실제 뇌의 혈관, 면역 세포, 수초화(myelination), 장거리 신경 회로 같은 요소들을 재현하지 못한다(28장). 오가노이드에서 발견된 표현형이 생체 뇌에서도 동일하게 나타나는지는 항상 검증이 필요한 질문이다. 마우스 생체 뇌 전체에서 1,947개 유전자를 한꺼번에 교란하고 결과를 단일 핵에서 읽은 실험이 2026년에 사전공개되었다(Shi et al. 2026, bioRxiv, 동료 심사 전). 이 실험은 Cas9 유전자를 지닌 유전자조작 마우스에 adeno-associated virus(AAV)로 포장한 gRNA 라이브러리를 안와 뒤 정맥(retro-orbital)으로 주사했다. AAV는 신경 조직에 효율적으로 감염되는 바이러스 벡터로, 이를 통해 1,947개의 질환 연관 유전자를 표적으로 하는 gRNA들을 뇌 전체에 광범위하게 전달할 수 있었다. 생후 16일 된 마우스(P16) 74마리에 주사하고 3~4주 뒤인 생후 37~44일에 뇌를 떼어 단일 핵 RNA-seq(snRNA-seq)로 분석했다. 분석한 핵은 NeuN 양성으로 골라낸 7,720,300개였고 참조 분류의 34개 class와 331개 subclass에 걸쳐 있었다. 교란 효과는 이를 뉴런 29개와 비뉴런 2개로 묶은 세포 유형에서 측정했다.

유전적 필수성(genetic essentiality)은 세포 유형에 따라 달랐다. 어떤 유전자를 교란했을 때 특정 세포 유형에서만 세포가 고갈(depletion)되는 현상이 관찰되었다. 분석한 뉴런은 분열하지 않으므로 교란으로 늘어날 수 없고 실제로 고갈만 관찰되었다. 중뇌와 후뇌의 비GABA성 뉴런(glutamatergic, serotonergic, dopaminergic neuron)과 시상의 glutamatergic neuron이 교란에 따른 고갈에 가장 취약해 보였다. 유전자마다 그 유전자에 의존하는 세포 유형의 패턴이 달랐다. 어떤 유전자는 뇌 전체에 걸쳐 광범위하게 필수적이었고 어떤 유전자는 특정 세포 유형에서만 필수적이었다. 이 결과는 경로마다 서로 다른 뉴런 유형의 생존이나 유지에 필요한 정도가 다르다는 뜻으로 해석되었다. 또한 교란들의 전사체 효과가 체계적인 모듈 구조를 이룬다는 점도 발견되었다. 효과가 있는 교란과 세포 유형의 쌍 1,218개를 계층적 군집 분석(clustering analysis)하면 몇 개의 모듈이 나타났다. 단백질 항상성과 미토콘드리아 항상성, 막 수송과 소포 항상성, RNA 스플라이싱, 여러 하위 모듈로 나뉜 크로마틴 리모델링, 뉴런 흥분성과 시냅스 신호전달 모듈이 그 예다. 서로 다른 유전자를 교란해도 같은 모듈에 속하는 교란들은 유사한 전사 프로파일을 보였다. 같은 생물학적 경로 위에 있는 유전자들은 망가졌을 때 비슷한 세포 반응을 낸다. 뉴런의 전사 반응 공간이 몇 개의 핵심 생물학적 프로그램 축을 따라 조직된다는 뜻이다.

NMDA 수용체 소단위(subunit)를 만드는 *Grin2a*와 *Grin2b*는 교란 효과가 대조적이었다(두 소단위의 구조와 질환은 21장). 두 유전자의 산물은 서로 가깝지만 사람에서 질환 연관성은 다르다. *GRIN2A* 변이는 주로 조현병(schizophrenia)과 연관되고 *GRIN2B* 변이는 자폐스펙트럼장애와 조기 발병 신경발달장애와 연관된다. 2/3층 IT 피질 glutamatergic neuron에서 두 교란이 함께 바꾼 유전자(padj < 0.1)의 효과 크기는 반대 방향으로 움직였다(Pearson R = -0.516). *Grin2b* 결실에 비해 *Grin2a* 결실은 활동 의존적 가소성 유전자들(*Bdnf*, *Nptx2*, *Rgs2*)을 높였고 *Grin2b* 결실은 구조적 재형성 유전자들(*Stmn1*, *Celsr2*, *Adamts2*)을 높였다. 두 유전자가 같은 수용체의 소단위이면서도 서로 다른 하류 전사 반응을 일으킨다는 이 결과는 질환 연관 차이의 기전 후보로 제시되었다. BAF 복합체 관련 유전자들은 오가노이드와 마우스 생체 뇌에서 모두 뚜렷한 효과를 냈지만 두 실험이 교란한 구성 유전자와 판독은 서로 달랐다. *ARID1B*는 Li et al. (2023)의 오가노이드 스크린에서 BAF 복합체 기능 장애의 대표 사례였고 Shi et al. (2026)의 생체 스크린에서는 *Smarcb1*과 *Smarcc2*를 교란하면 시상 glutamatergic neuron에서 시냅스 전달과 내재적 흥분성 관련 유전자의 발현이 줄었다. 오가노이드에서 BAF 복합체는 배쪽 종뇌 세포의 운명 결정에, 생체 마우스 뇌에서는 뉴런 기능 유전자 프로그램의 유지에 관여하는 것으로 해석되었다. 오가노이드에서는 세포 운명 결정, 즉 어떤 세포 유형이 생겨나는가에 대한 교란 효과가 두드러진 반면 마우스 생체 뇌에서는 이미 운명이 결정된 성숙한 세포의 기능 유지나 생존에 대한 효과가 주로 관찰되었다. 이 차이는 두 실험이 사람 세포와 마우스라는 다른 종을 썼고 다른 발달 시점을 포착하기 때문이기도 하고 오가노이드와 실제 뇌 사이의 세포 환경 차이 때문이기도 하다. 오가노이드 스크린은 신경 유도 직전의 배아체에서 교란을 시작했고 마우스 스크린은 생후 16일에 교란해 분열을 마친 뉴런을 읽었다.

---

**References**

Tian, R., Abarientos, A., Hong, J., Hashemi, S. H., Yan, R., Dräger, N., ... & Kampmann, M. (2021). Genome-wide CRISPRi/a screens in human neurons link lysosomal failure to ferroptosis. *Nature Neuroscience*, 24(7), 1020–1034. doi:10.1038/s41593-021-00862-0

Lancaster, M. A., Renner, M., Martin, C.-A., Wenzel, D., Bicknell, L. S., Hurles, M. E., ... & Knoblich, J. A. (2013). Cerebral organoids model human brain development and microcephaly. *Nature*, 501(7467), 373–379. doi:10.1038/nature12517

Li, C., Fleck, J. S., Martins-Costa, C., Burkard, T. R., Themann, J., Stuempflen, M., ... & Knoblich, J. A. (2023). Single-cell brain organoid screening identifies developmental defects in autism. *Nature*, 621(7978), 373–380. doi:10.1038/s41586-023-06473-y

Meng, X., Yao, D., Imaizumi, K., Chen, X., Kelley, K. W., Reis, N., ... & Pașca, S. P. (2023). Assembloid CRISPR screens reveal impact of disease genes in human neurodevelopment. *Nature*, 622(7982), 359–366. doi:10.1038/s41586-023-06564-w

Shi, T., Korshunova, M., Kim, S., DeTomaso, D., Zheng, X., Vishvanath, L., ... & Jin, X. (2026). Genome-scale functional mapping of the mammalian whole brain with in vivo Perturb-seq. *bioRxiv* (사전공개본, 동료 심사 전). doi:10.64898/2026.03.16.711480


---

> **주요 용어 안내**
>
> **CRISPR 스크리닝**: CRISPR 기술을 이용하여 수백~수천 개의 유전자를 체계적으로 교란하고 각 교란의 효과를 대규모로 분석하는 실험 방법. 오가노이드나 마우스 생체 뇌에서 수행된다.
>
> **유전적 필수성(genetic essentiality)**: 특정 유전자가 특정 세포 유형의 생존이나 기능에 필수적인 정도. 어떤 유전자는 뇌 전체에서 필수적이고 어떤 유전자는 특정 세포 유형에서만 필수적이다.
