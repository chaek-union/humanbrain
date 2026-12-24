# Chapter 21. Pleiotropy: 하나의 유전자, 여러 phenotype

앞의 두 장은 수렴을 다뤘다. 수백 개의 위험 유전자가 시냅스, 전사 조절, chromatin(크로마틴)이라는 세포 안의 세 자리로 모이고(19장) 그 수렴은 태아 중기의 심층 피질 projection neuron(투사 뉴런)에서 두드러진다(20장). 이 장은 반대 방향을 다룬다. 수렴이 "많은 유전자 → 몇 개의 경로"라면 이 장의 주제는 "하나의 유전자 → 여러 phenotype(표현형)"이다. 하나의 유전자가 여러 phenotype에 동시에 영향을 미치는 현상을 pleiotropy(다면발현)라 부른다. 이 용어는 1910년 독일 유전학자 Ludwig Plate가 처음 썼지만(Stearns 2010), pleiotropy가 얼마나 흔한지는 사람 유전체 전체를 조사할 수 있게 된 뒤에야 드러났다. Genome-wide association study(GWAS, 전장 유전체 연관 연구)의 신호가 유전체 전체에 넓게 퍼져 있다는 관찰은 pleiotropy가 어디에나 있을 수 있음을 뜻한다(Boyle et al. 2017). 신경발달 질환(neurodevelopmental disorder)에서도 그 예를 볼 수 있다. 같은 유전자의 변이가 어떤 사람에게서는 자폐스펙트럼장애(autism spectrum disorder)를, 다른 사람에게서는 조현병(schizophrenia)을, 또 다른 사람에게서는 지적장애(intellectual disability)를 일으킨다(Zhu et al. 2014).


# Pleiotropy의 세 유형

하나의 유전자가 여러 형질과 연관된다는 관찰이 같아도 그 메커니즘은 서로 다를 수 있다. 이런 cross-phenotype association(교차 표현형 연관성)은 세 유형으로 나뉜다(Solovieff et al. 2013). 첫 번째는 biological pleiotropy다. 유전 변이 혹은 유전자가 두 개 이상의 phenotype에 직접적이고 독립적인 생물학적 영향을 미치는 경우다. 같은 기능 원소가 여러 경로를 동시에 조절하므로 본래 의미의 pleiotropy에 해당한다. 스위스 아미 나이프 하나가 칼도 되고 가위도 되고 병따개도 되듯 하나의 유전자가 여러 형질에 직접 작용한다. 예를 들어 전압 의존성 L형 calcium channel(칼슘 채널)을 만드는 [*CACNA1C*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=CACNA1C) 유전자의 변이는 양극성 장애(bipolar disorder)와 조현병 모두와 연관된다. 두 번째는 mediated pleiotropy다. 유전 변이가 형질 A에 영향을 미치고 형질 A가 형질 B에 인과적으로 영향을 미치는 경우다. 이때 B에 대한 유전적 효과는 A를 거쳐 간접적으로 나타난다. Mediated pleiotropy는 겉으로는 biological pleiotropy와 구별하기 어렵다. 세 번째는 spurious pleiotropy다. 여러 형질 사이의 유전적 연관성이 phenotype 정의의 중복, population stratification(집단마다 allele 빈도가 달라 생기는 혼동), 혹은 연구 설계의 편향에서 비롯되는 경우다. 같은 유전자가 두 질환과 연관되어 있을 때 두 질환이 공유하는 경로를 겨냥한 약은 한 질환에는 이롭고 다른 질환에는 해로울 수 있다(Solovieff et al. 2013).

Solovieff et al. (2013)이 발표될 무렵 GWAS가 찾은 통계적으로 유의한 연관 신호는 이미 8,500개를 넘었고 많은 locus(유전체 위의 자리)가 서로 다른 질환과 반복적으로 연관되는 것으로 나타났다. 자가면역 질환만 봐도 *PTPN22* 유전자는 류마티스 관절염, 크론병, 전신홍반루푸스(SLE), 1형 당뇨병 모두와 연관되는데 같은 변이가 류마티스 관절염과 1형 당뇨병의 위험은 높이고 크론병의 위험은 낮춘다. 신경정신 질환에서는 이런 중복이 더 넓게 관찰되었다. 정신 유전체 컨소시엄(Psychiatric Genomics Consortium)이 자폐스펙트럼장애, 조현병, 양극성 장애, 주요우울장애(MDD), 주의력결핍과잉행동장애(ADHD)의 다섯 질환을 함께 분석하자, polygenic risk score(PRS)가 질환 사이에서 연관을 보였고 성인기에 시작하는 질환 사이에서 특히 뚜렷했다(Cross-Disorder Group of the Psychiatric Genomics Consortium 2013a). 조현병과 양극성 장애 사이의 genetic correlation(유전적 상관)은 약 0.68로 높았고 자폐스펙트럼장애와 조현병 사이도 약 0.16으로 낮지만 통계적으로 유의했다(Cross-Disorder Group of the Psychiatric Genomics Consortium 2013b). Genetic correlation은 두 형질의 유전적 관계를 나타내는 값으로(van Rheenen et al. 2019), 이 연구에서는 common variant(집단에서 빈도가 높은 변이)들이 두 질환의 위험에 미치는 효과 사이의 상관계수로 계산했고 -1에서 1 사이에 놓인다. 0.68이면 조현병 위험을 높이는 변이가 대체로 양극성 장애 위험도 높인다는 뜻이다. 두 질환은 임상 양상이 달라도 유전적 기반의 상당 부분을 공유한다. 경로 분석에서는 calcium channel 신호 유전자가 다섯 질환 모두에 관여한다는 근거가 나왔다(Cross-Disorder Group of the Psychiatric Genomics Consortium 2013a).


# 22q11.2 결실 증후군

Pleiotropy가 뚜렷하게 나타나는 예가 22q11.2 결실 증후군이다. 22번 염색체의 long arm(장완) 11.2 위치에 있는 결실이 이 증후군을 일으키는데 환자의 90% 이상이 가진 약 3 Mb 결실에는 단백질 코딩 유전자 46개와 그 밖의 유전자 44개가 들어 있다(Gur et al. 2017). 나머지 환자 대부분은 그 안쪽의 1.5 Mb 결실을 가진다(Rees et al. 2014). 이 copy number variant(CNV)가 만드는 임상 phenotype은 매우 다양하다. 1,402명을 조사한 연구에서 25세가 넘은 성인의 41%가 정신병적 장애를 보였고 아동에서 가장 흔한 진단은 ADHD(37.1%)였으며 모든 연령에서 불안장애가 기분장애보다 많았다(Schneider et al. 2014). 9~18세 아동 60명 가운데 30명(50%)이 자폐스펙트럼장애였고(Vorstman et al. 2006) 지적장애도 흔하다(Rees et al. 2014). 심장 기형, 구개 이상, 면역 결핍을 포함한 신체 증상도 동반된다(McDonald-McGinn et al. 2015; 뒤에 나오는 그림 21-2c). 그래서 같은 결실을 가진 환자가 정신과, 소아청소년과, 면역 클리닉, 심장내과에서 서로 다른 진단명을 받는다.

같은 결실을 가진 서로 다른 개인들이 왜 이렇게 다른 임상 phenotype을 보이는지는 아직 다 밝혀지지 않았다. 같은 크기의 결실을 가진 사람들 사이에서도 신체, 정신, 인지 증상이 크게 달라서 나머지 유전체의 유전 요인과 환경 요인, 우연한 요인이 함께 작용할 것으로 본다(Rees et al. 2014). 22q11.2 결실은 자폐스펙트럼장애, 발달 지연이나 지적장애, 조현병 환자 코호트의 0.1~1%에서 발견되는데(Olsen et al. 2018) 하나의 CNV치고는 높은 비율이다. [*SHANK2*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=SHANK2), [*NRXN1*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=NRXN1), [*CNTNAP2*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=CNTNAP2) 같은 개별 유전자의 변이도 여러 신경정신 질환과 연관된다. 변이 하나로도 병을 일으키는 Mendelian disease(멘델 질환) 유전자 가운데 여러 신경정신 질환에 걸친 사례는 따로 정리되어 있다(Zhu et al. 2014). *SHANK2*에서는 자폐스펙트럼장애와 지적장애를 가진 두 사람에게서 de novo CNV가, 다른 환자들에게서 de novo nonsense 변이와 부모에게서 물려받은 rare variant가 발견되었다(Berkel et al. 2010). 조현병 환자에게서는 *SHANK2*의 rare missense variant(빈도가 낮은 missense 변이)가 대조군보다 많았고(6.9% 대 3.9%) 기능을 분석한 네 변이는 모두 배양한 hippocampus(해마) 뉴런에서 시냅스 이상을 일으켰다(Peykov et al. 2015). *NRXN1*의 결실은 조현병(Marshall et al. 2017)과 뚜렛 증후군(Tourette syndrome)의 위험을 높이고(Huang et al. 2017) 여러 신경발달 질환과도 연관된다(Zhu et al. 2014). *CNTNAP2*의 homozygous(동형접합) 변이를 가진 아미시 아이들은 피질 이형성증과 국소 뇌전증을 보였고 발작이 시작된 뒤 언어 퇴행과 지적장애가 나타났다(Strauss et al. 2006). *CNTNAP2*는 자폐스펙트럼장애와 관련 신경발달 질환의 위험 유전자로도 꼽힌다(Peñagarikano & Geschwind 2012). 이 유전자들은 "자폐 유전자"이자 조현병 유전자이고 지적장애 유전자이기도 하다.


# 기능 방향과 gene dosage

같은 유전자의 변이라도 단백질 기능을 어느 방향으로 바꾸느냐에 따라 다른 phenotype이 나타날 수 있다. 그 예가 [*SCN2A*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=SCN2A) 유전자다. *SCN2A*는 Nav1.2라는 voltage-gated sodium channel(전압 의존성 나트륨 채널)을 만들고, 이 채널은 뉴런에서 action potential(활동 전위)을 일으키고 전파한다. 13장과 14장에서 잠깐 언급한 이 유전자를 여기서는 변이가 기능을 바꾸는 방향에 따라 살펴본다. *SCN2A*의 gain-of-function(GoF) 변이, 즉 빠른 inactivation(비활성화)이 느려지거나 inactivation에서 빨리 회복하거나 persistent sodium current(지속 나트륨 전류)가 늘어 채널 활성이 커지는 변이(Wolff et al. 2017)는 생후 12개월 이전에 발작이 시작되는 영아 뇌전증과 연관된다(Sanders et al. 2018; 그림 21-1). 활성을 크게 높이는 변이는 신생아기에 시작하는 경우가 많고 발달 지연이 뒤따르는 영아 뇌전증성 뇌병증으로, 덜 높이는 변이는 2세까지 멎는 양성 영아 발작으로 이어진다(Sanders et al. 2018). 채널이 과활성화되면 excitatory neuron(흥분성 뉴런)이 지나치게 흥분해 발작이 생긴다. 반면 채널 기능을 줄이거나 없애는 loss-of-function(LoF) 변이는 자폐스펙트럼장애, 지적장애와 연관된다(Ben-Shalom et al. 2017; Sanders et al. 2018). 이 아이들은 대개 생후 6개월 무렵까지 발달이 눈에 띄지 않다가 운동 발달이 조금 늦어지고 언어 발달이 크게 늦어진다. 지금까지 보고된 이런 아이의 약 3분의 1은 생후 12개월 이후, 흔히 18개월에서 4세 사이에 발작을 겪는다(Sanders et al. 2018; 그림 21-1c). 발작이 있는 아이가 유전자 검사를 더 많이 받으므로 이 비율은 실제보다 높게 나왔을 수 있다(Sanders et al. 2018). LoF 변이 가운데 일부는 더 일찍 뇌전증을 일으킨다. 발작이 늦게 시작하는 유형의 변이 다섯 가지를 가진 27명은 생후 3개월에서 3세 사이(중앙값 8개월)에 발작이 시작했고, 이 유형의 변이는 기능 실험에서 LoF로 나타났다(Berecki et al. 2022). 수도꼭지에 비유하면 GoF 변이는 나트륨 이온이 너무 많이 흐르게, LoF 변이는 너무 적게 흐르게 만든다. 마우스의 생후 첫 주(사람의 임신 후기부터 생후 1년에 해당)에는 Nav1.2가 피질 pyramidal neuron(피라미드 뉴런)의 axon(축삭)과 axon initial segment(축삭 시작 부위)에서 action potential을 일으키는 유일한 sodium channel이고 그 뒤에는 axon과 axon initial segment의 먼 쪽에서 Nav1.6으로 바뀐다(Spratt et al. 2019; 그림 21-1a). 발달 중인 excitatory neuron의 계산 모델에서는 자폐와 연관된 11개 변이가 모두 excitability(흥분성)를 낮췄지만 성숙한 뉴런 모델에서는 변화가 거의 없었다(Ben-Shalom et al. 2017; 그림 21-1b). *Scn2a* heterozygous(이형접합) 마우스의 prefrontal cortex(전전두 피질) pyramidal neuron은 생후 첫 주에 action potential을 덜 냈고 성숙한 뒤에는 dendrite(수상돌기)의 excitability와 excitatory 시냅스의 기능이 떨어졌다. 이 변화가 사회성과 의사소통 발달로 어떻게 이어지는지는 아직 밝혀지지 않았다(Spratt et al. 2019). *SCN2A*에서는 채널의 기능이 어느 방향으로, 얼마나 바뀌었는지에 따라 phenotype이 달라진다.

![그림 21-1. SCN2A 변이의 두 방향](../assets/figures/chapter21_figure1.png)

**그림 21-1. *SCN2A* 변이의 두 방향.** (a) 피질 excitatory neuron의 axon initial segment에 있는 Nav1.2 채널. gain-of-function(GoF) 변이는 빠른 inactivation을 늦추거나 회복을 앞당기거나 지속 전류를 늘려 나트륨 전류를 키우고, loss-of-function(LoF) 변이는 전류를 줄이거나 없앤다. 변이 채널만 그렸지만 환자는 대개 한 allele에만 변이가 있어 정상 채널도 함께 만든다. 화살표의 굵기는 늘고 주는 방향만 나타낸다. 마우스에서는 생후 첫 주(사람의 임신 후기부터 생후 1년에 해당)에 Nav1.2가 axon initial segment의 유일한 sodium channel이고, 그 뒤 먼 쪽이 Nav1.6으로 바뀐다. (b) 계산 모델이 예측한 excitability를 action potential의 개수로 나타낸 모식(가상의 예). 자폐(ASD)와 연관된 LoF 변이는 발달 중인 뉴런 모델에서 excitability를 낮췄고 성숙한 뉴런 모델에서는 거의 바꾸지 않았다. 뇌전증성 뇌병증(EE)과 연관된 GoF 변이의 excitability 증가는 성숙한 모델에도 남았다. 그림에 없는 양성 영아 발작 변이의 효과는 성숙한 모델에서 작았다. (c) 증상이 나타나는 시기. 진한 색은 발작이 주로 시작하는 시기이고 옅은 색은 그 밖에 발작이 시작하거나 이어질 수 있는 시기다. GoF 변이의 발작은 생후 12개월 이전에 시작한다. 뇌병증의 발작은 영아기가 지나도 이어지는 일이 많고 양성 영아 발작은 2세까지 멎는다. LoF 변이를 가진 아이는 대개 6개월 무렵까지 발달이 눈에 띄지 않다가 운동과 언어가 늦어진다(빗금). 자폐나 지적장애(ID)로 진단된 아이의 약 3분의 1은 12개월 이후, 흔히 18개월에서 4세 사이에 발작을 겪는다. 다른 LoF 변이는 생후 3개월에서 3세 사이에 시작하는 뇌전증(later-onset epilepsy)을 일으킨다. (Wolff et al. 2017, Ben-Shalom et al. 2017, Sanders et al. 2018, Spratt et al. 2019, Berecki et al. 2022의 내용을 모아 그린 개념 도식)

<iframe src="../assets/animations/scn2a-channel-gating.html" title="SCN2A 변이 방향에 따른 Nav1.2 채널 개폐와 뉴런 발화 변화" loading="lazy" style="display:block;width:100%;height:686px;margin:1.5em 0 1em;border:0">

![SCN2A 변이 방향에 따른 Nav1.2 채널 개폐와 뉴런 발화 변화](../assets/animations/scn2a-channel-gating.png)

</iframe>

위 애니메이션은 인간 *SCN2A* 변이의 배양 세포 측정에서 관찰된 생물물리 변화를 바탕으로 발달 중인 피질 pyramidal neuron의 axon initial segment(AIS)를 단순화한 계산 모델이며 뉴런의 membrane potential(막전위)과 ion channel(이온 채널)의 개폐를 시간에 따라 계산하는 Hodgkin-Huxley 방정식으로 얻은 모의 데이터다. 실제 환자 대다수는 한 allele에만 변이가 있으므로 GoF 변이와 LoF 변이 줄에는 정상 Nav1.2와 변이 Nav1.2를 절반씩 두었고 정상 allele 두 개를 가진 대조 조건을 Typical로 적었다(Ben-Shalom et al. 2017). 마우스에서는 생후 첫 주(사람의 임신 후기부터 생후 1년에 해당)에 Nav1.2가 AIS의 유일한 sodium channel로 작용하므로(Spratt et al. 2019) 이 시기의 AIS를 모델로 삼았다. Cell membrane(세포막) 안쪽 전위가 높아지는 depolarization 자극을 1회 느린 배속으로 보면 정상 채널은 발화 직후 세포 안쪽의 빠른 inactivation 마개가 곧바로 통로 입구를 막아 나트륨 이온 유입을 끊는다. 반면 대표 GoF 모델에서는 변이 채널이 더 낮은 전압에서 열리고 빠른 inactivation 마개가 느리게 닫히며 persistent sodium current가 남아 나트륨 전류가 커지고 회복도 빨라진다(Wolff et al. 2017; Ben-Shalom et al. 2017). LoF 변이에는 채널 단백질 자체가 만들어지지 않는 protein-truncating variant(PTV)와 막에 자리 잡은 채 통로가 막혀 나트륨 이온을 통과시키지 않는 missense 변이가 모두 있다. 여기서는 통로가 막힌 missense 변이를 대표 예시로 그렸으며 두 유형 모두 정상 채널을 방해하지 않은 채 전체 나트륨 전류를 줄인다(Ben-Shalom et al. 2017). 같은 지속 자극을 약함, 중간, 강함 세 단계로 높이면 GoF 변이는 action potential이 시작되는 발화 문턱이 낮아져 약한 자극에서도 먼저 발화하고 LoF 변이는 발화 문턱이 높아져 강한 자극에서야 남은 정상 채널을 통해 발화한다. 이 단순화 모의 모델의 강한 자극 조건에서는 발화 수가 GoF 7회, Typical 5회, LoF 3회로 갈라지며 이는 위 그림 21-1b가 보인 발달 중 뉴런 모델의 방향과 같다. GoF 변이는 영아 뇌전증과, LoF 변이는 자폐스펙트럼장애 및 지적장애와 연관된다. 다만 자폐스펙트럼장애나 지적장애로 진단된 LoF 변이 아이의 약 3분의 1은 생후 12개월 이후 발작을 겪고(Sanders et al. 2018) 다른 일부 LoF 변이는 생후 3개월에서 3세 사이(중앙값 8개월)에 시작하는 뇌전증과 연관된다(Berecki et al. 2022). 성숙한 *Scn2a* heterozygous 마우스에서 나타나는 dendrite excitability와 excitatory 시냅스 기능의 감소가 사람의 사회성과 의사소통 발달로 어떻게 이어지는지는 아직 밝혀지지 않았다(Spratt et al. 2019).

16p11.2 CNV에서는 gene dosage(유전자 용량)의 방향에 따라 phenotype이 달라진다. 16번 염색체 11.2 위치의 약 600 kb 구간을 포함하는 결실은 자폐스펙트럼장애 및 지적장애와 강하게 연관된다. 같은 구간의 중복(duplication), 즉 유전자 복제 수가 늘어나는 경우는 조현병의 위험 인자이고 자폐스펙트럼장애, 양극성 장애와도 연관된다(Weiss et al. 2008; McCarthy et al. 2009). 중복을 가진 아이에게도 언어 지연과 인지 저하가 흔하다(Shinawi et al. 2010). Gene dosage가 줄어드는 결실과 늘어나는 중복은 연관되는 질환의 조합이 다르다(그림 21-2a, b). 16p11.2에서 바뀌는 것은 구간 안 여러 유전자의 dosage여서, *SCN2A*처럼 한 단백질의 기능 방향이 바뀌는 경우와 기전이 다르다. 같은 구간의 결실과 중복은 거울처럼 반대되는 phenotype도 낸다. 결실을 가진 사람은 머리가 큰 편이고 중복을 가진 사람은 작은 쪽으로 치우친다(Shinawi et al. 2010; Steinman et al. 2016). 체중에서는 결실에 비만이, 중복에 저체중이 흔하다(Jacquemont et al. 2011). 이 구간의 유전자는 한 벌이 줄어도, 한 벌이 늘어도 머리 크기와 체중에 영향을 준다.

![그림 21-2. Gene dosage의 방향과 22q11.2 결실의 여러 phenotype](../assets/figures/chapter21_figure2.png)

**그림 21-2. Gene dosage의 방향과 22q11.2 결실의 여러 phenotype.** (a) 16p11.2 안의 약 600 kb 구간은 결실이면 한 벌, 중복이면 세 벌이 된다. 색은 없어지거나 늘어난 한 벌을 나타낸다. (b) 결실을 가진 사람은 머리가 크고 비만이 흔하며, 중복을 가진 사람은 머리가 작은 쪽으로 치우치고 저체중이 흔하다. 점은 머리둘레 z-score의 평균이고 가로선은 평균에서 위아래로 1 표준편차다(결실 127명, 중복 103명). 자폐와 발달 지연, 지적장애(ID)는 두 방향 모두에서 나타나고 조현병과 양극성 장애는 중복과 연관된다. (c) 22q11.2 결실의 90% 이상은 약 3 Mb이고 나머지 대부분은 그 안쪽의 1.5 Mb다. (a)와 (c)의 염색체는 축척이 서로 다르다. 같은 결실이 뇌, 입천장, 심장, 면역 기관에 증상을 낸다. 정신병적 장애는 1,402명을 조사한 연구에서 25세가 넘은 성인, ADHD는 같은 연구의 아동, 자폐는 다른 연구의 9~18세 60명에서 나온 비율이다. (Steinman et al. 2016, McCarthy et al. 2009, Shinawi et al. 2010, Jacquemont et al. 2011, Gur et al. 2017, Rees et al. 2014, Schneider et al. 2014, Vorstman et al. 2006, McDonald-McGinn et al. 2015의 내용을 모아 그린 개념 도식)


# Omnigenic model과 네트워크 pleiotropy

앞의 예는 모두 특정 유전자나 CNV의 pleiotropy였다. 2017년에 발표된 omnigenic model(옴니제닉 모델)은 이 범위를 거의 모든 유전자로 넓힌다(Boyle et al. 2017). 이 모델에 따르면 한 조직에서 조절 효과를 가진 거의 모든 변이가 그 조직을 거치는 여러 질환에 약한 효과를 낼 수 있어서 pleiotropy는 어디에나 있을 수 있다. 이 모델은 복잡 형질(complex trait)의 GWAS가 왜 그토록 많은 locus를 지목하는지에서 출발한다. 조현병에서 GWAS가 찾은 locus는 2009년 환자 3,000명에서 1개였고 2014년 환자 35,000명에서 108개로 늘었으며(Visscher et al. 2017), 환자 약 7만 7천 명과 대조군 약 24만 명을 분석한 2022년 연구에서는 287개가 되었다(Trubetskoy et al. 2022). 이론적으로 표본이 충분히 커지면 질환 관련 세포에서 발현되는 거의 모든 유전자가 통계적으로 유의한 신호를 보일 것으로 예측된다. 관련 세포 유형의 gene regulatory network(유전자들이 서로의 발현을 조절하며 이루는 연결망)는 매우 촘촘하게 연결되어 있어서 그 안의 어떤 유전자를 건드리더라도 효과가 네트워크를 타고 퍼져 core gene(핵심 유전자)에 도달한다. Core gene은 질환 phenotype에 직접적인 생물학적 효과를 미치는 소수의 유전자다. Peripheral gene(주변 유전자)은 core gene의 발현을 조절해 간접적인 효과를 낸다. 네트워크가 충분히 촘촘하다면 질환 관련 세포 유형에서 발현되는 모든 유전자가 peripheral gene이 될 수 있다.

네트워크가 이렇게 촘촘하면 하나의 유전자가 여러 경로에 영향을 미친다. 같은 이유로 여러 유전자의 효과가 하나의 경로로 모이기도 한다. 이 가정을 받아들이면 수렴과 pleiotropy를 한 네트워크의 두 모습으로 해석할 수 있다. 이 모델을 비판하는 논문도 나왔다. 이 모델의 핵심 가정은 질환마다 core gene이 비교적 적다는 것인데, 흔한 성인 질환이 polygenic이라는 사실은 여러 보완 기전을 갖춘 견고한 생물학 체계와 맞고 이 모델은 그 복잡성을 과소평가할 수 있다(Wray et al. 2018). 그래서 core gene을 찾는 일이 실험 설계를 이끌어서는 안 되고, 정밀의료를 위해서는 환자를 유전적으로 나누는 일(patient stratification)에 힘써야 한다는 주장이다(Wray et al. 2018). 반면 omnigenic model의 저자들은 거의 모든 유전자가 간접적으로 기여하더라도 core gene과 그 경로가 질환 생물학을 설명하고 약물 표적을 알려 줄 수 있다고 본다(Boyle et al. 2017). Pleiotropy를 네트워크로 설명하는 관점은 이 장의 끝에서 다시 다룬다.


# Postsynaptic density와 GluN2 subunit의 분화

Excitatory 시냅스에서 신호를 받는 postsynaptic 쪽에는 receptor(수용체), scaffold protein(스캐폴드 단백질), 신호 효소가 모인 단백질 복합체인 postsynaptic density(PSD)가 있다(Emes & Grant 2012). 사람 neocortex(신피질)의 PSD에서는 1,461개 단백질이 확인되었고 이 단백질의 유전자 변이로 생기는 신경 및 정신 질환은 133가지다(Bayés et al. 2011). PSD 단백질이 효모에서 사람까지 늘어난 과정은 [Chapter 23](../part5/chapter23.md)에서 다룬다. 척추동물의 공통 조상에서 일어난 두 차례의 whole-genome duplication(WGD, 전장 유전체 중복)으로 NMDA receptor의 NR2 subunit(소단위) 하나가 GluN2A, GluN2B, GluN2C, GluN2D 네 subunit이 되었다(Ryan et al. 2013). 이 subunit들은 receptor의 핵심 구조는 공유하지만 세포 안쪽에 있는 C-terminal domain(CTD, C 말단 도메인)의 서열이 서로 다르다. GluN2A와 GluN2B의 CTD는 아미노산 서열이 29%만 같다. 두 CTD를 암호화하는 exon(엑손)을 서로 맞바꾼 두 계통의 knock-in 마우스에서 여덟 가지 행동을 측정하자, 행동들은 어느 CTD 부분을 필요로 하느냐에 따라 네 그룹으로 나뉘었다(Ryan et al. 2013; 그림 21-3). Reversal learning(역전 학습), associative learning(연합 학습), motor learning(운동 학습)에서는 두 CTD가 서로를 대신할 수 있었다. Perceptual learning(지각 학습), 불안, motor coordination(운동 협응)에는 GluN2B CTD에만 있는 부분이, locomotor activity(운동량)에는 GluN2A CTD에만 있는 부분이, impulsivity(충동성)에는 두 CTD 각각의 고유한 부분이 필요했다. WGD로 생긴 두 유전자는 서로 다른 행동에 필요한 단백질로 진화했다. 이 실험은 하나의 CTD가 여러 행동을 함께 조절하는 pleiotropy를 subunit별로 나누어 보였다(Ryan et al. 2013).

![그림 21-3. GluN2A와 GluN2B의 CTD를 맞바꾼 마우스](../assets/figures/chapter21_figure3.png)

**그림 21-3. GluN2A와 GluN2B의 CTD를 맞바꾼 마우스.** (a) 척추동물 공통 조상의 두 차례(1R, 2R) WGD로 NR2 하나가 GluN2A, GluN2B, GluN2C, GluN2D 넷이 되었다. 무척추동물인 초파리는 이 WGD를 거치지 않았다. (b) NMDA receptor는 GluN1 두 개와 GluN2 두 개로 이루어진다(Lee et al. 2014). GluN2A와 GluN2B는 세포 안쪽의 C-terminal domain(CTD)이 29%만 같다. 두 계통의 knock-in 마우스는 CTD를 암호화하는 exon만 서로 맞바꾸었다. GluN2A2B(CTR)는 GluN2A에 GluN2B의 CTD를, GluN2B2A(CTR)는 GluN2B에 GluN2A의 CTD를 단다. 각 계통에서 다른 쪽 GluN2 유전자는 그대로이며 그림에는 바뀐 receptor만 그렸다. 꼬리의 색이 CTD가 온 subunit을 나타낸다. (c) 다섯 장치로 잰 여덟 가지 행동. Open field에서는 움직인 거리(점선)로 locomotor activity를, 안쪽 구역(회색)에 처음 들어가기까지 걸린 시간으로 impulsivity를 쟀다. 채운 원은 그 계통에서 행동이 달라졌다는 뜻이고 빈 원은 달라지지 않았다는 뜻이다. 행동은 어느 CTD 부분을 필요로 하느냐에 따라 네 그룹으로 나뉜다. (Ryan et al. 2013의 Figure 1, 5, 6을 바탕으로 다시 그림)


# Purifying selection과 위험 변이의 유지

Purifying selection(정화 선택)은 해로운 변이를 집단에서 낮은 빈도로 묶어 두는 자연선택이다(Zeng et al. 2018). 뇌에서 높게 발현되는 특정 exon에는 집단에서 rare missense variant가 적게 쌓여 exon의 뇌 발현량과 rare missense variant 부담 사이에 역상관이 나타난다(Uddin et al. 2014). 이런 exon을 critical exon이라 부른다. De novo variant(DNV)가 생긴 exon 가운데 critical exon의 비율은 자폐스펙트럼장애 환자에서 45%(256개 중 116개)로 진단받지 않은 형제의 28%(84개 중 24개)보다 높았다(Uddin et al. 2014). 강한 purifying selection을 받는 유전자에서도 위험 변이는 집단에 계속 남는다. 이를 설명하는 원리의 하나가 mutation-selection balance(변이-선택 균형)다. 사람은 평균적으로 exome(엑솜)에 DNV를 약 1개 가지고 태어난다(Uddin et al. 2014). 선택이 기존 변이를 제거하는 속도보다 새로운 변이가 생겨나는 속도가 충분히 빠르다면 집단 내에서는 항상 어느 정도의 위험 변이가 유지된다(Veltman & Brunner 2012). 새는 양동이에 물을 계속 채우는 상황과 비슷하다. 선택이 구멍으로 물을 빼내지만 매 세대 새 변이라는 물이 계속 들어오기 때문에 양동이가 완전히 비지 않는다. 22q11.2 결실처럼 penetrance(침투율)가 높은 CNV도 대부분 de novo로 생긴다(McDonald-McGinn et al. 2015). 뇌에서 발현되는 유전자가 받는 purifying selection은 [Chapter 23](../part5/chapter23.md)에서 더 자세히 다룬다. 28가지 복잡 형질 가운데 23개에서 선택 신호가 나왔고 형질마다 SNP의 약 6%가 효과를 가졌는데, 이 관찰은 자연선택에서 pleiotropy가 하는 역할을 보여 준다고 해석되었다(Zeng et al. 2018).


# 암과 신경발달 질환이 공유하는 유전자

자폐스펙트럼장애의 위험 유전자들 중 상당수는 동시에 암 유전자이기도 하다(Crawley et al. 2016). 두 질환이 공유하는 유전자들은 chromatin remodeling(크로마틴 리모델링)과 유전체 유지, transcription factor(전사인자), 핵으로 이어지는 신호 전달 경로라는 기능을 함께 가진다. *CHD8*이 한 예다. *CHD8*은 자폐스펙트럼장애의 중요한 위험 유전자이고(Bernier et al. 2014) 유전자 발현 조절에 관여하는 자폐 유전자 가운데 가장 잘 알려진 유전자다(Satterstrom et al. 2020). 그런데 *CHD8*은 위암, 대장암과도 연관되어 있다. 위암 조직에서는 *CHD8* 발현이 정상 조직보다 낮았고 암세포주에서 *CHD8* 발현이 줄면 증식이 늘었다(Bernier et al. 2014). CHD8 단백질은 ATP 의존성 chromatin remodeler로(Crawley et al. 2016), 사람 neural progenitor cell(NPC, 신경 전구세포)에서는 5,658개 유전자에 걸친 7,324곳에 결합했고(Sugathan et al. 2014) 사람 태아 중기 뇌에서도 4,428곳에 결합했는데 그 대부분이 promoter(프로모터)와 겹쳤다(Cotney et al. 2015). NPC에서 CHD8 발현을 한 allele을 잃은 수준으로 줄이자 1,756개 유전자의 발현이 바뀌었고 CHD8이 직접 결합하지 않으면서 발현이 줄어든 유전자에는 자폐 연관 유전자가 많았다. CHD8이 결합한 유전자에는 암 관련 유전자 집합도 많았다(Sugathan et al. 2014). 마우스 피질이 발달하는 동안 *Chd8* 발현을 줄이면 NPC의 증식과 분화에 이상이 생기고 성체가 된 뒤 뉴런 형태와 행동이 달라졌다(Durak et al. 2016). [*ARID1B*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=ARID1B)도 두 질환 모두와 연관된다. *ARID1B*는 SWI/SNF chromatin remodeling 복합체의 subunit을 만들고(Crawley et al. 2016) 이 유전자의 haploinsufficiency(반수체 불충분)는 자폐스펙트럼장애와 지적장애를 일으킨다(Jung et al. 2017). 대규모 exome 연구에서 *ARID1B*의 병원성 변이는 지적장애의 가장 흔한 원인 가운데 하나로 나온다(van der Sluijs et al. 2019). *Arid1b* heterozygous 마우스에서는 medial ganglionic eminence(MGE, 내측 신경절융기)의 interneuron progenitor가 덜 증식해 피질의 GABAergic interneuron이 줄었다(Jung et al. 2017). 암에서는 SWI/SNF subunit이 44개 연구가 보고한 사람 종양의 19.6%에서 변이되어 있고 변이 양상이 [*TP53*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=TP53)처럼 넓으며(Kadoch et al. 2013), *ARID1B*의 somatic variant(체세포 변이)도 여러 암과 연관된다. 다만 병원성 germline variant(생식계열 변이)를 가진 환자에서는 악성 종양 여부가 기록된 97명 가운데 1명(1.0%)만 악성 종양을 겪었다. 이 변이가 암 위험을 높일 가능성은 낮지만 더 오래 추적해야 한다(van der Sluijs et al. 2019).

*PTEN*은 암과 신경발달 질환을 연결하는 pleiotropy의 예로 자주 인용된다. PTEN 단백질은 PIP3를 탈인산화하여 PI3K/AKT/mTOR 신호 전달 경로를 억제하는 phosphatase(인산분해효소)인데, 이 경로는 세포의 성장과 생존을 조절한다. *PTEN*은 산발성 암에서 가장 자주 불활성화되는 tumor suppressor gene(종양 억제 유전자) 가운데 하나다(Hollander et al. 2011). COSMIC 데이터베이스에는 28가지 암종에서 2,700개가 넘는 [*PTEN*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=PTEN) 변이가 올라 있다(Hopkins et al. 2014). 같은 유전자에 germline variant가 생기면 PTEN 과오종 종양 증후군(PTEN hamartoma tumour syndrome, PHTS)으로 묶이는 드문 증후군들이 생긴다. 그 가운데 가장 잘 알려진 카우덴 증후군(Cowden syndrome)은 환자의 약 80%가 *PTEN* germline variant를 가진다(Hollander et al. 2011). 이런 과오종 질환 환자들은 때로 자폐와 비슷한 행동 특성과 과성장, 대두증(macrocephaly)을 보인다(Butler et al. 2005). 자폐와 대두증이 있는 18명 가운데 3명(17%)(Butler et al. 2005), 임상에서 *PTEN* 검사를 받은 자폐 환자 60명 가운데 5명(8.3%, 모두 대두증)(Varga et al. 2009)에서 *PTEN* 변이가 발견되었고 두 연구는 대두증이 있는 자폐 아동에게 *PTEN* 검사를 하라고 제안했다. Neural stem cell(신경 줄기세포)과 progenitor(전구세포)에서 *Pten*을 없앤 마우스에서는 이 세포들이 더 많이 증식하고 세포 죽음이 줄고 세포가 커져 뇌가 커지고 조직 구조가 비정상이 된다(Groszer et al. 2001; 그림 21-4a). 분화한 피질 뉴런에서만 *Pten*을 없애도 Akt/mTor/S6k 경로가 켜지면서 뇌가 커지고 dendrite와 axon이 비대해지며 시냅스가 늘었다(Kwon et al. 2006). 온몸에서 *Pten*을 한 벌만 잃은 heterozygous 마우스에서는 여러 장기에 병변이 생겼다. 암컷 20마리 모두에 자궁내막의 복합 비정형 증식이 있었고 갑상샘과 전립선에도 일부에서 상피 병변이 있었다(그림 21-4b). 장 폴립은 7~18주령 17마리 모두에 있었으나 조사한 폴립 47개 가운데 23개는 위를 덮은 상피가 정상인 림프성 폴립이었다. 6~22주령 20마리의 뇌에서는 병변이 발견되지 않았다(Podsypanina et al. 1999). mTOR 경로의 pleiotropy는 약물 반응에서도 나타난다. 라파마이신(rapamycin)은 mTOR를 특이적으로 억제하는 약으로 일부 질환의 치료에 쓰인다(Li et al. 2014). 결절성 경화증 모델인 *Tsc2* heterozygous(*Tsc2*+/−) 마우스, 즉 mTOR가 계속 과활성화된 마우스에서 라파마이신은 생후 dendritic spine(수상돌기 가시) pruning의 결함과 자폐스펙트럼장애 유사 사회적 행동을 바로잡았다(Tang et al. 2014). 이 구제 효과는 mTOR 억제를 통한 autophagy(자가포식) 복원에 의존했다. mTOR가 과활성화되면 autophagy가 억제되고 과잉 dendritic spine이 제거되지 않아 synaptic pruning(시냅스 가지치기)이 이루어지지 않는데, 라파마이신이 mTOR를 억제하면 autophagy가 회복되고 과잉 spine이 제거된다. 결절성 경화증 환자에게 라파마이신 유사체를 시험하면서 자폐 특성을 결과 지표에 넣은 임상시험도 있다. 암 치료에 쓰는 약을 자폐 치료에 다시 쓰자는 제안의 예다(Crawley et al. 2016). 이런 관찰은 pharmacological pleiotropy(약리학적 다면발현)의 사례다. mTOR라는 같은 분자 표적이 암세포의 증식과 자폐스펙트럼장애 모델의 synaptic pruning에 모두 관여한다.

![그림 21-4. Pten을 잃은 neural progenitor cell과 epithelial cell](../assets/figures/chapter21_figure4.png)

**그림 21-4. *Pten*을 잃은 neural progenitor cell과 epithelial cell.** PTEN은 PI3K가 만든 PIP3를 탈인산화해 AKT와 mTOR로 가는 신호를 줄인다(이 경로는 9장에서 다룬다). (a) Neural stem cell과 progenitor에서 *Pten*을 없앤 마우스. 위는 배아의 대뇌반구 단면이고 아래는 피질벽을 확대한 조각이다. 이 세포들이 더 많이 증식하고 덜 죽고 커져서 뇌가 커지고 조직 구조가 흐트러지지만 progenitor가 어떤 세포가 될지는 거의 그대로다. 뇌 크기의 차이는 모식이다. (b) 온몸에서 *Pten*을 한 벌 잃은 heterozygous 마우스. Epithelial cell(상피세포)이 증식해 자궁내막에는 조사한 암컷 모두에서, 갑상샘과 전립선에는 일부에서 병변이 생겼다. 자궁내막은 18~39주령 암컷, 갑상샘과 전립선은 6~22주령의 다른 무리에서 조사했다. 야생형 암컷 12마리 가운데 1마리에도 자궁내막에 같은 병변이 한 곳 있었다. 샘 단면은 이 변화를 나타낸 모식이다. 두 마우스는 *Pten*을 잃은 세포와 정도가 다르므로 병변의 빈도를 서로 비교할 수 없다. (Groszer et al. 2001, Podsypanina et al. 1999의 내용을 모아 그린 개념 도식)

RAS 경로의 유전자도 암과 신경발달 질환 모두에 관여한다. RAS/MAPK 경로 유전자의 germline variant는 RASopathy라 불리는 발달 증후군들을 일으키는데, 대부분은 경로의 신호를 늘리는 변이이고 그 정도는 암을 일으키는 somatic variant보다 대개 약하다(Tidyman & Rauen 2009). RASopathy에는 신경섬유종증 1형, 누난 증후군(Noonan syndrome), 코스텔로 증후군(Costello syndrome), 심장-안면-피부 증후군(cardio-facio-cutaneous syndrome) 등이 속하고(Rauen 2013) 이 증후군들은 특징적인 얼굴, 심장 결함, 피부 이상, 신경인지 발달 지연, 악성 종양 소인을 함께 보인다(Tidyman & Rauen 2009). 누난 증후군의 약 절반은 [*PTPN11*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=PTPN11) 변이로 생긴다. 인지 장애의 정도는 사람마다 다르고 *PTPN11*처럼 RAS보다 위쪽 단계의 유전자에 변이가 있는 사람은 인지 장애가 가볍거나 없다(Kim & Baek 2019). 코스텔로 증후군은 [*HRAS*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=HRAS)의 germline variant로 생기고 발달 지연과 지적장애, 악성 종양을 함께 보인다. 이 *HRAS* 변이는 암에서 흔한 GoF 변이와 같은 glycine 12와 glycine 13 자리에 있다(Kim & Baek 2019). 심장-안면-피부 증후군은 지적장애를 보이며 변이가 확인된 환자의 75%가 [*BRAF*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=BRAF) 변이를 가진다(Kim & Baek 2019). 같은 경로 유전자의 somatic variant는 아이와 어른의 암에서 모두 발견된다. *PTPN11*의 somatic variant는 증후군이 없는 소아 골수단구성 백혈병(juvenile myelomonocytic leukemia, JMML)의 34%를 차지하고(Tartaglia et al. 2003) *BRAF*의 somatic missense variant는 악성 흑색종의 66%에서 발견되며(Davies et al. 2002) RAS 유전자 가운데서는 *KRAS*의 변이가 암에서 가장 흔하다(Prior et al. 2012). Germline variant로 RAS 경로가 조금 과활성화되면 발달 증후군이 되고 somatic variant로 더 크게 과활성화되면 암이 생긴다(Tidyman & Rauen 2009). 세포 성장, 증식, chromatin 조절에 관여하는 유전자들은 태아의 뇌 발달과 성인 조직 모두에 필수적이다. NPC는 정해진 시점에 증식을 멈추고 분화해야 하며 이 과정에 *PTEN*, [*TSC1*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=TSC1)과 *TSC2*, [*CHD8*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=CHD8), *ARID1B* 같은 유전자들이 관여한다. 다만 방향은 유전자마다 다르다. *Pten*을 없애면 neural progenitor cell이 더 많이 증식하지만(Groszer et al. 2001) *Chd8*이나 *Arid1b*가 줄면 progenitor가 덜 증식한다(Durak et al. 2016; Jung et al. 2017). 신경발달 질환과 암의 차이는 세포가 증식하는 시기에서 올 수 있다. 유전체 유지의 오류가 태아기에는 neuronal progenitor가 증식하는 결정적 시기에 생기고 성인기에는 종양이 생기기 쉬운 세포에서 더 흔하다는 설명이다(Crawley et al. 2016).

# 수렴과 pleiotropy의 관계

수렴과 pleiotropy는 하나의 gene regulatory network를 서로 다른 쪽에서 본 결과로 해석할 수 있다. 수렴은 네트워크의 입력 쪽에서 본 결과다. 수백 개의 서로 다른 유전자가 손상되어도 그 효과는 시냅스, 전사 조절, chromatin이라는 같은 자리와 피질 발달의 같은 시기로 모인다. Pleiotropy는 출력 쪽에서 본 결과다. 하나의 유전자가 손상되면 그 효과가 네트워크로 퍼져 여러 경로, 여러 세포 유형, 여러 임상 phenotype에 도달한다. 대도시의 교통망에 비유하면 많은 도로가 몇 개의 교차로로 모여드는 것이 수렴이고, 그 교차로 하나가 막혀 도시 여러 곳의 도로가 밀리는 것이 pleiotropy다. 도로가 촘촘하게 이어질수록 두 현상이 모두 뚜렷해진다. 이 설명은 세포의 gene regulatory network가 촘촘하게 연결되어 있다는 omnigenic model의 가정(Boyle et al. 2017)을 바탕으로 한다. 자폐스펙트럼장애 위험 유전자들이 시냅스, 전사 조절, chromatin의 세 자리로 수렴하는 것(19장)과, 그 수렴이 특정 발달 시점과 세포 유형에서 두드러지는 것(20장), 그리고 같은 유전자들이 자폐스펙트럼장애, 조현병, 지적장애 모두에 걸쳐 pleiotropy를 보이는 것(이 장)은 모두 이 관점으로 설명할 수 있다.

정신질환의 진단 기준인 DSM은 자폐스펙트럼장애, 조현병, 지적장애, ADHD를 서로 다른 진단으로 나눈다. 그러나 이 질환들의 위험 유전자는 많이 겹친다. 22q11.2 결실 하나가 이 네 질환 모두를 일으킬 수 있다. *SCN2A*에서는 변이의 방향만 바뀌어도 진단이 뇌전증에서 자폐스펙트럼장애로 달라진다. Gene regulatory network의 관점에서 보면 이 진단들은 연속적인 생물학적 공간의 서로 다른 위치에 임상에서 붙인 이름일 수 있다. 그렇다면 각 진단을 뚜렷한 경계를 가진 natural kind(자연 종류)로 보기 어렵다. Pleiotropy는 치료 개발도 어렵게 만든다. 여러 생물학적 과정에 동시에 기여하는 유전자를 약으로 표적하면 의도하지 않은 부수 효과가 생길 가능성이 크다. 한편으로는 한 가지 개입이 여러 측면의 병리에 함께 영향을 미칠 수도 있다. 수렴은 치료 표적의 후보를 좁혀 주고, pleiotropy는 한 표적을 조절했을 때 영향이 미칠 범위를 알려 준다.

---

References

Solovieff, N., Cotsapas, C., Lee, P. H., Purcell, S. M., & Smoller, J. W. (2013). Pleiotropy in complex traits: challenges and strategies. *Nature Reviews Genetics*, 14(7), 483–495. doi:10.1038/nrg3461

Zhu, X., Need, A. C., Petrovski, S., & Goldstein, D. B. (2014). One gene, many neuropsychiatric disorders: lessons from Mendelian diseases. *Nature Neuroscience*, 17(6), 773–781. doi:10.1038/nn.3713

Boyle, E. A., Li, Y. I., & Pritchard, J. K. (2017). An expanded view of complex traits: from polygenic to omnigenic. *Cell*, 169(7), 1177–1186. doi:10.1016/j.cell.2017.05.038

Cross-Disorder Group of the Psychiatric Genomics Consortium. (2013a). Identification of risk loci with shared effects on five major psychiatric disorders: a genome-wide analysis. *Lancet*, 381(9875), 1371–1379. doi:10.1016/S0140-6736(12)62129-1

Cross-Disorder Group of the Psychiatric Genomics Consortium. (2013b). Genetic relationship between five psychiatric disorders estimated from genome-wide SNPs. *Nature Genetics*, 45(9), 984–994. doi:10.1038/ng.2711

Emes, R. D., & Grant, S. G. N. (2012). Evolution of synapse complexity and diversity. *Annual Review of Neuroscience*, 35, 111–131. doi:10.1146/annurev-neuro-062111-150433

Ryan, T. J., Kopanitsa, M. V., Indersmitten, T., Nithianantharajah, J., Afinowi, N. O., Pettit, C., ... & Komiyama, N. H. (2013). Evolution of GluN2A/B cytoplasmic domains diversified vertebrate synaptic plasticity and behavior. *Nature Neuroscience*, 16(1), 25–32. doi:10.1038/nn.3277

Uddin, M., Tammimies, K., Pellecchia, G., Alipanahi, B., Hu, P., Wang, Z., ... & Scherer, S. W. (2014). Brain-expressed exons under purifying selection are enriched for de novo mutations in autism spectrum disorder. *Nature Genetics*, 46(7), 742–747. doi:10.1038/ng.2980

Zeng, J., de Vlaming, R., Wu, Y., Robinson, M. R., Lloyd-Jones, L. R., Yengo, L., ... & Yang, J. (2018). Signatures of negative selection in the genetic architecture of human complex traits. *Nature Genetics*, 50(5), 746–753. doi:10.1038/s41588-018-0101-4

Ben-Shalom, R., Keeshen, C. M., Berrios, K. N., An, J. Y., Sanders, S. J., & Bender, K. J. (2017). Opposing effects on NaV1.2 function underlie differences between SCN2A variants observed in individuals with autism spectrum disorder or infantile seizures. *Biological Psychiatry*, 82(3), 224–232. doi:10.1016/j.biopsych.2017.01.009

Crawley, J. N., Heyer, W.-D., & LaSalle, J. M. (2016). Autism and cancer share risk genes, pathways, and drug targets. *Trends in Genetics*, 32(3), 139–146. doi:10.1016/j.tig.2016.01.001

Tang, G., Gudsnuk, K., Kuo, S.-H., Cotrina, M. L., Rosoklija, G., Sosunov, A., ... & Sulzer, D. (2014). Loss of mTOR-dependent macroautophagy causes autistic-like synaptic pruning deficits. *Neuron*, 83(5), 1131–1143. doi:10.1016/j.neuron.2014.07.040

Stearns, F. W. (2010). One hundred years of pleiotropy: a retrospective. *Genetics*, 186(3), 767–773. doi:10.1534/genetics.110.122549

van Rheenen, W., Peyrot, W. J., Schork, A. J., Lee, S. H., & Wray, N. R. (2019). Genetic correlations of polygenic disease traits: from theory to practice. *Nature Reviews Genetics*, 20(10), 567–581. doi:10.1038/s41576-019-0137-z

Gur, R. E., Bassett, A. S., McDonald-McGinn, D. M., Bearden, C. E., Chow, E., Emanuel, B. S., ... & The International 22q11.2 Deletion Syndrome Brain Behavior Consortium. (2017). A neurogenetic model for the study of schizophrenia spectrum disorders: the International 22q11.2 Deletion Syndrome Brain Behavior Consortium. *Molecular Psychiatry*, 22(12), 1664–1672. doi:10.1038/mp.2017.161

Rees, E., Kirov, G., Sanders, A., Walters, J. T. R., Chambert, K. D., Shi, J., ... & Owen, M. J. (2014). Evidence that duplications of 22q11.2 protect against schizophrenia. *Molecular Psychiatry*, 19(1), 37–40. doi:10.1038/mp.2013.156

Schneider, M., Debbané, M., Bassett, A. S., Chow, E. W. C., Fung, W. L. A., van den Bree, M. B. M., ... & International Consortium on Brain and Behavior in 22q11.2 Deletion Syndrome. (2014). Psychiatric disorders from childhood to adulthood in 22q11.2 deletion syndrome: results from the International Consortium on Brain and Behavior in 22q11.2 Deletion Syndrome. *American Journal of Psychiatry*, 171(6), 627–639. doi:10.1176/appi.ajp.2013.13070864

Vorstman, J. A. S., Morcus, M. E. J., Duijff, S. N., Klaassen, P. W. J., Heineman-de Boer, J. A., Beemer, F. A., ... & van Engeland, H. (2006). The 22q11.2 deletion in children: high rate of autistic disorders and early onset of psychotic symptoms. *Journal of the American Academy of Child & Adolescent Psychiatry*, 45(9), 1104–1113. doi:10.1097/01.chi.0000228131.56956.c1

McDonald-McGinn, D. M., Sullivan, K. E., Marino, B., Philip, N., Swillen, A., Vorstman, J. A. S., ... & Bassett, A. S. (2015). 22q11.2 deletion syndrome. *Nature Reviews Disease Primers*, 1, 15071. doi:10.1038/nrdp.2015.71

Olsen, L., Sparsø, T., Weinsheimer, S. M., Dos Santos, M. B. Q., Mazin, W., Rosengren, A., ... & Werge, T. (2018). Prevalence of rearrangements in the 22q11.2 region and population-based risk of neuropsychiatric and developmental disorders in a Danish population: a case-cohort study. *Lancet Psychiatry*, 5(7), 573–580. doi:10.1016/S2215-0366(18)30168-8

Berkel, S., Marshall, C. R., Weiss, B., Howe, J., Roeth, R., Moog, U., ... & Rappold, G. A. (2010). Mutations in the SHANK2 synaptic scaffolding gene in autism spectrum disorder and mental retardation. *Nature Genetics*, 42(6), 489–491. doi:10.1038/ng.589

Peykov, S., Berkel, S., Schoen, M., Weiss, K., Degenhardt, F., Strohmaier, J., ... & Rappold, G. A. (2015). Identification and functional characterization of rare SHANK2 variants in schizophrenia. *Molecular Psychiatry*, 20(12), 1489–1498. doi:10.1038/mp.2014.172

Marshall, C. R., Howrigan, D. P., Merico, D., Thiruvahindrapuram, B., Wu, W., Greer, D. S., ... & CNV and Schizophrenia Working Groups of the Psychiatric Genomics Consortium. (2017). Contribution of copy number variants to schizophrenia from a genome-wide study of 41,321 subjects. *Nature Genetics*, 49(1), 27–35. doi:10.1038/ng.3725

Huang, A. Y., Yu, D., Davis, L. K., Sul, J. H., Tsetsos, F., Ramensky, V., ... & Smit, J. (2017). Rare copy number variants in NRXN1 and CNTN6 increase risk for Tourette syndrome. *Neuron*, 94(6), 1101–1111.e7. doi:10.1016/j.neuron.2017.06.010

Strauss, K. A., Puffenberger, E. G., Huentelman, M. J., Gottlieb, S., Dobrin, S. E., Parod, J. M., ... & Morton, D. H. (2006). Recessive symptomatic focal epilepsy and mutant contactin-associated protein-like 2. *New England Journal of Medicine*, 354(13), 1370–1377. doi:10.1056/NEJMoa052773

Peñagarikano, O., & Geschwind, D. H. (2012). What does CNTNAP2 reveal about autism spectrum disorder? *Trends in Molecular Medicine*, 18(3), 156–163. doi:10.1016/j.molmed.2012.01.003

Wolff, M., Johannesen, K. M., Hedrich, U. B. S., Masnada, S., Rubboli, G., Gardella, E., ... & Møller, R. S. (2017). Genetic and phenotypic heterogeneity suggest therapeutic implications in SCN2A-related disorders. *Brain*, 140(5), 1316–1336. doi:10.1093/brain/awx054

Sanders, S. J., Campbell, A. J., Cottrell, J. R., Moller, R. S., Wagner, F. F., Auldridge, A. L., ... & Bender, K. J. (2018). Progress in understanding and treating SCN2A-mediated disorders. *Trends in Neurosciences*, 41(7), 442–456. doi:10.1016/j.tins.2018.03.011

Spratt, P. W. E., Ben-Shalom, R., Keeshen, C. M., Burke, K. J., Clarkson, R. L., Sanders, S. J., & Bender, K. J. (2019). The autism-associated gene Scn2a contributes to dendritic excitability and synaptic function in the prefrontal cortex. *Neuron*, 103(4), 673–685.e5. doi:10.1016/j.neuron.2019.05.037

Berecki, G., Howell, K. B., Heighway, J., Olivier, N., Rodda, J., Overmars, I., ... & Petrou, S. (2022). Functional correlates of clinical phenotype and severity in recurrent SCN2A variants. *Communications Biology*, 5, 515. doi:10.1038/s42003-022-03454-1

Weiss, L. A., Shen, Y., Korn, J. M., Arking, D. E., Miller, D. T., Fossdal, R., ... & Daly, M. J. (2008). Association between microdeletion and microduplication at 16p11.2 and autism. *New England Journal of Medicine*, 358(7), 667–675. doi:10.1056/NEJMoa075974

McCarthy, S. E., Makarov, V., Kirov, G., Addington, A. M., McClellan, J., Yoon, S., ... & Sebat, J. (2009). Microduplications of 16p11.2 are associated with schizophrenia. *Nature Genetics*, 41(11), 1223–1227. doi:10.1038/ng.474

Shinawi, M., Liu, P., Kang, S.-H. L., Shen, J., Belmont, J. W., Scott, D. A., ... & Lupski, J. R. (2010). Recurrent reciprocal 16p11.2 rearrangements associated with global developmental delay, behavioural problems, dysmorphism, epilepsy, and abnormal head size. *Journal of Medical Genetics*, 47(5), 332–341. doi:10.1136/jmg.2009.073015

Jacquemont, S., Reymond, A., Zufferey, F., Harewood, L., Walters, R. G., Kutalik, Z., ... & Froguel, P. (2011). Mirror extreme BMI phenotypes associated with gene dosage at the chromosome 16p11.2 locus. *Nature*, 478(7367), 97–102. doi:10.1038/nature10406

Steinman, K. J., Spence, S. J., Ramocki, M. B., Proud, M. B., Kessler, S. K., Marco, E. J., ... & Sherr, E. H. (2016). 16p11.2 deletion and duplication: characterizing neurologic phenotypes in a large clinically ascertained cohort. *American Journal of Medical Genetics Part A*, 170(11), 2943–2955. doi:10.1002/ajmg.a.37820

Visscher, P. M., Wray, N. R., Zhang, Q., Sklar, P., McCarthy, M. I., Brown, M. A., & Yang, J. (2017). 10 years of GWAS discovery: biology, function, and translation. *American Journal of Human Genetics*, 101(1), 5–22. doi:10.1016/j.ajhg.2017.06.005

Trubetskoy, V., Pardiñas, A. F., Qi, T., Panagiotaropoulou, G., Awasthi, S., Bigdeli, T. B., ... & van Os, J. (2022). Mapping genomic loci implicates genes and synaptic biology in schizophrenia. *Nature*, 604(7906), 502–508. doi:10.1038/s41586-022-04434-5

Wray, N. R., Wijmenga, C., Sullivan, P. F., Yang, J., & Visscher, P. M. (2018). Common disease is more complex than implied by the core gene omnigenic model. *Cell*, 173(7), 1573–1580. doi:10.1016/j.cell.2018.05.051

Bayés, À., van de Lagemaat, L. N., Collins, M. O., Croning, M. D. R., Whittle, I. R., Choudhary, J. S., & Grant, S. G. N. (2011). Characterization of the proteome, diseases and evolution of the human postsynaptic density. *Nature Neuroscience*, 14(1), 19–21. doi:10.1038/nn.2719

Lee, C.-H., Lü, W., Michel, J. C., Goehring, A., Du, J., Song, X., & Gouaux, E. (2014). NMDA receptor structures reveal subunit arrangement and pore architecture. *Nature*, 511(7508), 191–197. doi:10.1038/nature13548

Veltman, J. A., & Brunner, H. G. (2012). De novo mutations in human genetic disease. *Nature Reviews Genetics*, 13(8), 565–575. doi:10.1038/nrg3241

Bernier, R., Golzio, C., Xiong, B., Stessman, H. A., Coe, B. P., Penn, O., ... & Eichler, E. E. (2014). Disruptive CHD8 mutations define a subtype of autism early in development. *Cell*, 158(2), 263–276. doi:10.1016/j.cell.2014.06.017

Satterstrom, F. K., Kosmicki, J. A., Wang, J., Breen, M. S., De Rubeis, S., An, J.-Y., ... & Buxbaum, J. D. (2020). Large-scale exome sequencing study implicates both developmental and functional changes in the neurobiology of autism. *Cell*, 180(3), 568–584.e23. doi:10.1016/j.cell.2019.12.036

Sugathan, A., Biagioli, M., Golzio, C., Erdin, S., Blumenthal, I., Manavalan, P., ... & Talkowski, M. E. (2014). CHD8 regulates neurodevelopmental pathways associated with autism spectrum disorder in neural progenitors. *Proceedings of the National Academy of Sciences*, 111(42), E4468–E4477. doi:10.1073/pnas.1405266111

Cotney, J., Muhle, R. A., Sanders, S. J., Liu, L., Willsey, A. J., Niu, W., ... & Noonan, J. P. (2015). The autism-associated chromatin modifier CHD8 regulates other autism risk genes during human neurodevelopment. *Nature Communications*, 6, 6404. doi:10.1038/ncomms7404

Durak, O., Gao, F., Kaeser-Woo, Y. J., Rueda, R., Martorell, A. J., Nott, A., ... & Tsai, L.-H. (2016). Chd8 mediates cortical neurogenesis via transcriptional regulation of cell cycle and Wnt signaling. *Nature Neuroscience*, 19(11), 1477–1488. doi:10.1038/nn.4400

Jung, E.-M., Moffat, J. J., Liu, J., Dravid, S. M., Gurumurthy, C. B., & Kim, W.-Y. (2017). Arid1b haploinsufficiency disrupts cortical interneuron development and mouse behavior. *Nature Neuroscience*, 20, 1694–1707. doi:10.1038/s41593-017-0013-0

van der Sluijs, P. J., Jansen, S., Vergano, S. A., Adachi-Fukuda, M., Alanay, Y., AlKindy, A., ... & Santen, G. W. E. (2019). The ARID1B spectrum in 143 patients: from nonsyndromic intellectual disability to Coffin–Siris syndrome. *Genetics in Medicine*, 21(6), 1295–1307. doi:10.1038/s41436-018-0330-z

Kadoch, C., Hargreaves, D. C., Hodges, C., Elias, L., Ho, L., Ranish, J., & Crabtree, G. R. (2013). Proteomic and bioinformatic analysis of mammalian SWI/SNF complexes identifies extensive roles in human malignancy. *Nature Genetics*, 45(6), 592–601. doi:10.1038/ng.2628

Hollander, M. C., Blumenthal, G. M., & Dennis, P. A. (2011). PTEN loss in the continuum of common cancers, rare syndromes and mouse models. *Nature Reviews Cancer*, 11(4), 289–301. doi:10.1038/nrc3037

Hopkins, B. D., Hodakoski, C., Barrows, D., Mense, S. M., & Parsons, R. E. (2014). PTEN function: the long and the short of it. *Trends in Biochemical Sciences*, 39(4), 183–190. doi:10.1016/j.tibs.2014.02.006

Butler, M. G., Dasouki, M. J., Zhou, X.-P., Talebizadeh, Z., Brown, M., Takahashi, T. N., ... & Eng, C. (2005). Subset of individuals with autism spectrum disorders and extreme macrocephaly associated with germline PTEN tumour suppressor gene mutations. *Journal of Medical Genetics*, 42(4), 318–321. doi:10.1136/jmg.2004.024646

Varga, E. A., Pastore, M., Prior, T., Herman, G. E., & McBride, K. L. (2009). The prevalence of PTEN mutations in a clinical pediatric cohort with autism spectrum disorders, developmental delay, and macrocephaly. *Genetics in Medicine*, 11(2), 111–117. doi:10.1097/GIM.0b013e31818fd762

Groszer, M., Erickson, R., Scripture-Adams, D. D., Lesche, R., Trumpp, A., Zack, J. A., ... & Wu, H. (2001). Negative regulation of neural stem/progenitor cell proliferation by the Pten tumor suppressor gene in vivo. *Science*, 294(5549), 2186–2189. doi:10.1126/science.1065518

Kwon, C.-H., Luikart, B. W., Powell, C. M., Zhou, J., Matheny, S. A., Zhang, W., ... & Parada, L. F. (2006). Pten regulates neuronal arborization and social interaction in mice. *Neuron*, 50(3), 377–388. doi:10.1016/j.neuron.2006.03.023

Podsypanina, K., Ellenson, L. H., Nemes, A., Gu, J., Tamura, M., Yamada, K. M., ... & Parsons, R. (1999). Mutation of Pten/Mmac1 in mice causes neoplasia in multiple organ systems. *Proceedings of the National Academy of Sciences*, 96(4), 1563–1568. doi:10.1073/pnas.96.4.1563

Li, J., Kim, S. G., & Blenis, J. (2014). Rapamycin: one drug, many effects. *Cell Metabolism*, 19(3), 373–379. doi:10.1016/j.cmet.2014.01.001

Tidyman, W. E., & Rauen, K. A. (2009). The RASopathies: developmental syndromes of Ras/MAPK pathway dysregulation. *Current Opinion in Genetics & Development*, 19(3), 230–236. doi:10.1016/j.gde.2009.04.001

Rauen, K. A. (2013). The RASopathies. *Annual Review of Genomics and Human Genetics*, 14, 355–369. doi:10.1146/annurev-genom-091212-153523

Kim, Y. E., & Baek, S. T. (2019). Neurodevelopmental aspects of RASopathies. *Molecules and Cells*, 42(6), 441–447. doi:10.14348/molcells.2019.0037

Tartaglia, M., Niemeyer, C. M., Fragale, A., Song, X., Buechner, J., Jung, A., ... & Gelb, B. D. (2003). Somatic mutations in PTPN11 in juvenile myelomonocytic leukemia, myelodysplastic syndromes and acute myeloid leukemia. *Nature Genetics*, 34(2), 148–150. doi:10.1038/ng1156

Davies, H., Bignell, G. R., Cox, C., Stephens, P., Edkins, S., Clegg, S., ... & Futreal, P. A. (2002). Mutations of the BRAF gene in human cancer. *Nature*, 417(6892), 949–954. doi:10.1038/nature00766

Prior, I. A., Lewis, P. D., & Mattos, C. (2012). A comprehensive survey of Ras mutations in cancer. *Cancer Research*, 72(10), 2457–2467. doi:10.1158/0008-5472.CAN-11-2612


---

> **주요 용어 안내**
>
> **Pleiotropy(다면발현)**: 하나의 유전자나 변이가 여러 가지 서로 다른 형질에 동시에 영향을 미치는 현상. 같은 변이가 한 사람에게는 자폐스펙트럼장애, 다른 사람에게는 뇌전증으로 나타날 수 있는 이유를 설명한다.
>
> **gain-of-function(GoF) / loss-of-function(LoF) 변이**: 변이의 결과로 단백질의 기능이 과도해지거나(GoF) 줄거나 없어지는(LoF) 것. 같은 유전자라도 변이의 방향에 따라 임상 결과가 크게 다를 수 있다.
>
> **Omnigenic model(옴니제닉 모델)**: 질환 관련 세포에서 발현되는 거의 모든 유전자가 조절 네트워크를 통해 간접적으로 질환에 기여할 수 있다는 모델. 수천 개 유전자의 작은 효과가 더해져 위험이 된다.
