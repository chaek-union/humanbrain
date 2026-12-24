# Chapter 29. 롱리드 시퀀싱과 isoform의 세계

분자생물학에서 숏리드(short-read) RNA 시퀀싱은 오랫동안 뇌 전사체를 이해하는 표준 도구였다. 150bp의 짧은 단편으로 수백만 개의 RNA 분자를 읽어내는 이 기술은 어떤 유전자가 발현되는지를 높은 민감도로 탐지할 수 있지만 하나의 유전자에서 만들어지는 여러 transcript isoform 중 어느 것이 실제로 발현되는지를 구분하기 어렵다는 한계를 안고 있다. 짧은 단편들은 전체 RNA 분자의 중간 어딘가에서 나온 것이어서 그 RNA의 5′ 말단이 어디에서 시작하고 3′ 말단이 어디에서 끝나는지, 그리고 그 사이에 어떤 엑손들이 어떤 순서로 이어져 있는지를 보여주지 못한다. 마치 한 권의 책에서 임의로 뽑은 수백만 개의 짧은 문장 단편들로부터 그 책에 몇 가지 이야기가 들어 있는지, 그리고 각 이야기의 처음과 끝이 어디인지를 알아내려는 시도와 비슷하다. 예를 들어 "그는 문을 열었다"라는 구절만 봐서는 그것이 추리 소설인지 로맨스인지, 아니면 같은 단어를 쓰는 두 개의 다른 이야기인지 알 수 없다. 전체 맥락을 봐야 한다. Full-length transcript를 직접 읽으면 수십만 개의 isoform이 뇌 발달 단계와 세포 유형에 따라 다르게 발현되는 모습이 보이고 그 차이는 시냅스의 성질과 신경발달 질환의 위험에도 관련된다. 이 장에서는 롱리드 기술이 어떻게 작동하는지, 뇌 전사체 연구에서 어떤 발견이 이루어졌는지, RNA 결합 단백질이 스플라이싱 프로그램을 어떻게 조율하는지, 그리고 그 조절이 어긋날 때 어떤 신경발달 질환과 연결되는지를 살펴본다. 1장(그림 1-2)을 비롯한 앞선 장들에서 RNA-seq는 “어떤 유전자가 얼마나 켜졌는가”를 묻는 도구로 등장했다. 같은 유전자가 켜졌더라도 그 유전자가 만드는 RNA와 단백질의 버전은 다를 수 있다. 롱리드 시퀀싱은 발현량에 더해 isoform의 구조까지 보여준다.


# 숏리드의 구조적 한계와 롱리드 플랫폼

숏리드 기반 RNA 시퀀싱의 핵심 과정은 RNA를 짧은 단편으로 분절한 뒤 그 단편들을 참조 유전체에 매핑하여 발현량을 추정하는 것이다. 이 전략은 유전자 수준의 발현 분석에서는 잘 작동한다. 발현되는 유전자의 목록을 만들고 각 유전자의 상대적 발현량을 비교하는 데 숏리드 RNA-seq는 정밀하고 재현 가능하다. 그러나 isoform 수준에서는 multi-mapping(한 read가 여러 isoform에 똑같이 정렬되는 일) 문제가 생긴다. 두 isoform이 같은 엑손을 공유하면 그 공유 엑손에서 읽힌 짧은 단편들이 어느 isoform에서 왔는지를 정할 수 없다(Stark et al. 2019). 컴퓨터 알고리즘이 통계적 추론으로 이 문제를 줄이려 하지만 엑손 공유가 많고 alternative splicing 부위가 여럿인 유전자일수록 추론의 불확실성이 쌓인다. [NRXN1](https://www.genecards.org/cgi-bin/carddisp.pl?gene=NRXN1)과 [SHANK3](https://www.genecards.org/cgi-bin/carddisp.pl?gene=SHANK3) 같은 신경발달 유전자가 그런 예다. 마우스 선조체에서 Shank3 cDNA만 골라 롱리드로 읽으면 서로 다른 transcript가 545종 나온다(Lu et al. 2024). 이런 유전자에서는 숏리드만으로 isoform을 정량하기가 특히 어렵다. 주석(annotation)에 없는 새 isoform은 짧은 read를 이어 붙여 transcript를 다시 짜야 찾을 수 있는데 공유 엑손 때문에 모든 isoform을 찾아내기 어렵다(Kovaka et al. 2023).

롱리드 시퀀싱은 이 문제를 크게 줄인다. 현재 두 가지 플랫폼이 주류를 이루고 있다. Pacific Biosciences(PacBio)의 Iso-Seq는 RNA를 cDNA로 바꾼 다음 cDNA 분자 하나하나를 원형으로 이어 붙이고 중합효소가 이 원형 주형을 여러 바퀴 돌며 읽은 결과를 합쳐 정확한 read 하나를 만든다. 이 방식을 circular consensus sequencing(CCS)이라 부르고 그렇게 얻은 read를 HiFi read라 한다(Wenger et al. 2019). 사람 유전체 DNA를 읽은 HiFi read는 평균 13.5 kb 길이에서 99.8%의 정확도를 보였고(Wenger et al. 2019) DNA HiFi read의 중앙 정확도는 이후 99.9%를 넘었다(Logsdon et al. 2020). 사람 transcript는 대개 200 bp에서 5 kb로 이보다 짧으므로 Iso-Seq에서는 cDNA 한 분자를 50~60바퀴 읽는다(Al'Khafaji et al. 2023). Oxford Nanopore Technologies(ONT)의 nanopore 시퀀싱은 합성 막에 박힌 단백질 구멍(nanopore)으로 모터 단백질이 DNA나 RNA 가닥을 통과시킬 때 생기는 전류 변화를 측정하여 염기 서열을 읽는 다른 원리를 쓴다(Logsdon et al. 2020; Stark et al. 2019). 전류는 그 순간 구멍 안에 들어 있는 여러 염기의 조합(k-mer)에 따라 달라지고 신경망 같은 알고리즘이 이 전류 기록을 염기 서열로 바꾼다(Logsdon et al. 2020; Kovaka et al. 2023). DNA에서는 100 kb가 넘는 ultra-long read도 얻을 수 있지만(Logsdon et al. 2020) RNA-seq에서 nanopore read는 1~10 kb다(Stark et al. 2019). Nanopore는 RNA를 cDNA로 바꾸지 않고 RNA 가닥을 직접 읽을 수도 있다(direct RNA sequencing). Direct RNA sequencing은 cDNA 합성에서 생기는 transcript 조각남과 RNA 화학 변형 정보의 손실을 피하지만 cDNA 시퀀싱보다 오류가 많다(Kovaka et al. 2023). 두 플랫폼 모두 transcript 하나를 처음부터 끝까지 read 하나로 읽을 수 있다(Kovaka et al. 2023). Isoform의 5′ 말단과 3′ 말단이 같은 read 안에 들어 있으므로 어떤 엑손들이 어떤 순서로 연결되어 있는지를 직접 관찰할 수 있다.


# 엑손 수준에서 보이는 발달 전환과 SCN2A

롱리드 시퀀싱이 없더라도 엑손 수준의 발현 분석만으로 발달 과정에서 일어나는 뚜렷한 isoform 전환을 포착할 수 있는 경우가 있다. Liang et al. (2021)은 전압 개폐 나트륨 채널(voltage-gated sodium channel) 유전자 네 개, SCN1A, SCN2A, SCN3A, SCN8A에서 상호배타적으로 사용되는 한 쌍의 엑손을 추적함으로써 이를 보여주었다. 이 네 유전자는 모두 다섯 번째 단백질 코딩 엑손의 두 가지 버전, 즉 신생아형 엑손 5N과 성체형 엑손 5A를 가지고 있다. 두 엑손은 상호배타적(mutually exclusive)이어서 하나의 transcript에는 둘 중 하나만 포함된다. 두 엑손은 아미노산 30개를 만드는데 유전자마다 그 가운데 한 개에서 세 개만 다르다. 이 작은 차이로도 나트륨 채널의 생물리 특성이 달라진다. 연구진은 BrainSpan 데이터베이스를 포함한 783개의 인간 뇌 RNA-seq 샘플에서 엑손 수준의 발현을 분석했다. 성숙한 인간 신피질에서는 네 유전자 모두 엑손 5A가 5N보다 최소 4배 이상 높게 발현되었다. 그런데 발달 초기로 거슬러 올라가면 상황이 뒤집힌다. SCN2A, SCN3A, SCN8A에서 5N에서 5A로의 전환이 수정 후 24주에서 생후 6세 사이에 뇌 전체에서 동기화되어 일어났다. 마우스에서는 같은 전환이 배아 15.5일이나 그 전에 시작된다. 인간의 전환이 생후 6세까지 이어지는 점은 22장에서 다루는 인간 뇌의 synaptic neoteny(유형성숙), 즉 느린 성숙과 같은 방향이다.

SCN2A는 뇌전증, 발달 지연, 자폐스펙트럼장애의 주요 원인 유전자 가운데 하나다(Liang et al. 2021). SCN2A의 gain-of-function(GoF) 변이와 loss-of-function(LoF) 변이가 서로 다른 표현형과 발병 시기를 보이는 문제는 21장에서 다룬다. 엑손 5N과 5A의 splice isoform은 채널의 생물리 특성을 바꾸므로 발달 시기와 변이에 따라 표현형이 달라지는 현상의 일부를 설명할 수 있다(Liang et al. 2021). 예를 들어 SCN2A의 뇌전증성 뇌병증 변이 T236S, E999K, S1336Y는 5A isoform보다 5N isoform에서 전기생리 특성이 더 크게 바뀌었다. 그러나 이 연구는 동시에 숏리드 기반 분석의 한계도 드러낸다. Liang et al. (2021)이 추적한 것은 상호배타적 엑손 한 쌍의 사용 비율이었다. SCN2A에는 엑손 5 이외에도 여러 alternative splicing 부위가 존재하며 엑손 5A를 포함하는 transcript가 실제로 어떤 full-length isoform인지, 즉 다른 대체 엑손들과 어떤 조합으로 연결되어 있는지는 숏리드로는 알 수 없다. 개별 엑손의 발달 전환은 보이지만 그 엑손이 속한 전체 분자의 정체는 여전히 가려져 있다. 롱리드 시퀀싱이 이 빈틈을 채운다.


# 발달하는 신피질의 isoform 다양성

Patowary et al. (2024)은 PsychENCODE Phase 2의 일환으로 수정 후 15~17주(PCW)의 발달 중인 인간 신피질에서 발아 층(germinal zone, GZ)과 피질판(cortical plate, CP)을 미세절제(microdissection)로 분리하고 각각에서 PacBio HiFi Iso-Seq를 수행했다(태아 피질의 층과 이를 떼어내는 과정은 그림 3-1과 3-2). 6명의 공여자로부터 3,300만 개 이상의 read를 얻어 총 214,516개의 서로 다른 isoform을 찾았고 이 가운데 72.6%는 Gencode v33 주석에 없는 새 isoform이었다. 7,000개 이상의 새 엑손도 함께 발견되었다. 72.6%는 임신 중기 신피질이라는 한 조직에서 찾은 isoform 가운데 Gencode v33에 없던 것의 비율이다. 새 transcript 가운데 92,422개는 단백질을 만들 것으로 예측되어 proteoform(같은 유전자에서 나오는 서로 다른 단백질 형태) 후보 92,422개가 더해졌다. GZ와 CP 사이에서는 수천 건의 isoform switch가 관찰되었다. 여러 isoform을 발현하는 10,809개 유전자 가운데 2,679개가 두 구역에서 isoform 사용 비율이 달랐고 1,669개 유전자는 전체 발현량이 바뀌지 않은 채 isoform만 바꾸었다. GZ는 증식 중인 radial glia(방사 글리아)와 intermediate progenitor cell(IPC)이 많은 구역이고 CP는 뉴런이 많은 구역이다. 신경 전구세포가 분열을 멈추고 분열 후(post-mitotic) 뉴런이 되는 이 과정에서 많은 유전자가 다른 isoform으로 바뀐다는 것이 Patowary et al. (2024)의 핵심 발견이다. 이 isoform switch는 RNA 조절 도메인이나 단백질 구조를 바꿀 것으로 예측되었다. 전구세포와 뉴런이 서로 다른 단백질 버전을 쓸 수 있다는 뜻이다. 추가 공여자 3명의 GZ와 CP에서 세포 7,189개를 롱리드로 읽고 숏리드 자료와 바코드가 맞는 4,281개를 분석한 단일 세포 자료에서는 초기 단계 excitatory neuron(흥분성 뉴런)이 다른 세포 유형보다 isoform 다양성이 가장 높았다. 이 세포들은 radial glia에서 막 분화한 직후의 미성숙 뉴런들인데 이 단계에서 isoform 수준의 분류를 수행하면 유전자 발현량 수준의 분류에서는 보이지 않는 새로운 세포 상태(cell state)들이 드러났다. 새로 드러난 상태는 갓 태어나 이동하는 excitatory neuron의 세 상태와 전구세포에서 뉴런으로, 그리고 뉴런이 성숙하는 쪽으로 넘어가는 중간 상태였다. 이 세포 상태들은 유전자 단위의 기존 군집 분석에서는 나뉘지 않았다.


# RNA 결합 단백질이 조율하는 스플라이싱 프로그램

전구세포가 뉴런으로 분화할 때 어떤 엑손을 넣고 어떤 엑손을 뺄지는 RNA 결합 단백질(RNA-binding protein, RBP)이 정한다. 스플라이싱은 pre-mRNA가 스플라이소솜(spliceosome)에서 처리되는 과정인데 스플라이소솜이 어떤 스플라이싱 부위를 인식하고 사용할지는 그 주변 서열에 결합하는 RBP들의 조합으로 정해진다(Jeong et al. 2025). 발달 중인 뇌에서 세포 유형에 따라 서로 다른 RBP들이 발현되고 그 RBP들이 각 세포 유형에 특화된 스플라이싱 패턴을 만들어낸다. Patowary et al. (2024)의 isoform 사용 네트워크에서는 GZ와 CP에 서로 다르게 많은 두 module의 hub transcript에 RBP인 [ELAVL1](https://www.genecards.org/cgi-bin/carddisp.pl?gene=ELAVL1), RBFOX2, CELF2의 isoform이 있었고 같은 module에 이 RBP들의 표적도 많았다. ELAVL1은 HuR로도 불리며 뉴런 밖 조직에서 널리 발현되고 뉴런에서 발현되는 Hu 단백질은 ELAVL2, ELAVL3, ELAVL4다(Vuong et al. 2016). ELAVL 단백질은 주로 U와 AU가 많은 서열에 붙어 mRNA의 안정성과 번역 효율을 조절하며 ELAVL1도 자기 transcript를 포함한 표적의 3′UTR에 붙어 안정성을 높인다(Vuong et al. 2016; Patowary et al. 2024). RBFOX2는 RBFOX1, RBFOX3(NeuN)과 같은 RBFOX 계열로 RNA의 (U)GCAUG 서열에 붙고 세 Rbfox 유전자는 모두 뇌에서 널리 발현된다(Vuong et al. 2016). CELF2가 속한 CELF 계열은 핵에서 엑손을 넣거나 빼고 세포질에서는 표적 mRNA의 3′UTR에 붙어 번역이나 안정성을 조절한다(Bruel et al. 2025). 같은 계열의 [CELF4](https://www.genecards.org/cgi-bin/carddisp.pl?gene=CELF4)에 병적 변이가 생기면 신경발달 질환이 나타나고 마우스에서 Celf4는 흥분성 신경 전달과 시냅스 발달에 관여한다(Bruel et al. 2025).

안준용 연구실을 포함한 연구자들의 총설(Jeong et al. 2025)은 뇌 발달 과정에서 RBP들이 스플라이싱을 어떻게 조절하고 그 조절이 어긋날 때 자폐스펙트럼장애와 어떻게 연결되는지를 정리했다. RBP들은 협력적 결합, 경쟁적 결합, 자기 조절, 상호 조절의 복잡한 네트워크를 이루며 스플라이싱 결과를 결정한다. [PTBP1](https://www.genecards.org/cgi-bin/carddisp.pl?gene=PTBP1)(polypyrimidine tract-binding protein 1)과 그 paralog(한 유전자가 중복된 뒤 갈라져 생긴 유전자)인 PTBP2는 서로 다른 유전자이며 전구세포에서 뉴런으로의 전환 과정에서 발현 패턴이 크게 변한다(Boutz et al. 2007). 전구세포에서는 PTBP1이 높게 발현되어 신경 특이적 엑손들의 포함을 막지만 분화가 진행되면서 PTBP1이 감소하고 PTBP2가 증가해 신경 특이적 스플라이싱 패턴이 열린다(Boutz et al. 2007; Vuong et al. 2016). FMRP는 *FMR1* 유전자가 만드는 RBP이고 FMRP가 기능을 잃으면 취약 X 증후군이 생긴다. 마우스 뇌에서 FMRP가 붙는 transcript 842개가 확인되었고 그 가운데에는 시냅스전과 시냅스후 단백질을 만드는 transcript가 많았으며 FMRP는 표적 mRNA에서 리보솜을 멈춰 번역을 억제한다(Darnell et al. 2011). FMRP는 *Mbnl1*의 번역과 스플라이싱도 조절한다(Jeong et al. 2025). FMRP, RBFOX1/2/3, PTBP1/2, NOVA1/2, CELF4 같은 자폐 연관 RBP는 신경 transcript뿐 아니라 다른 RBP의 스플라이싱과 안정성도 조절해 네트워크를 이룬다(Jeong et al. 2025). 이 RBP 네트워크의 교란은 전사 후 조절의 여러 단계로 퍼져 분자 이상을 키울 수 있다(Jeong et al. 2025). [RBFOX1](https://www.genecards.org/cgi-bin/carddisp.pl?gene=RBFOX1) 유전자의 chromosomal translocation과 CNV는 자폐스펙트럼장애와 연관되어 있으며(Lee et al. 2016) RBFOX1이 엑손을 고르는 기전은 18장에서 다룬다.


# NRXN1 isoform의 세포 유형별 스플라이싱

NRXN1은 시냅스전(presynaptic) 세포 부착 분자로서 시냅스후 막의 neurexin 결합 단백질, 특히 neuroligin과 결합하여 시냅스 특이성과 적절한 시냅스 회로 형성을 결정하는 데 핵심적인 역할을 한다. NRXN1 유전자 안의 드문 결실은 자폐스펙트럼장애, 조현병, 지적장애와 연관되어 있지만 증상이 없는 부모에게서 물려받는 경우도 많다(Cosemans et al. 2020; 질환 사이의 공유는 21장). 이 유전자에는 6개의 주요 alternative splicing 부위(SS1~SS6)가 있고 각 부위에서 두 가지 이상의 선택이 가능하여 이론적으로는 수천 가지의 단백질을 만들어낼 수 있다. 그러나 실제로 인간 뇌에서 얼마나 많고 다양한 isoform이 존재하는지, 그리고 그 isoform들이 세포 유형에 따라 어떻게 다른지는 숏리드 기술로는 파악하기 어려웠다. NRXN1은 성인 뇌와 hiPSC 유래 뉴런에서 발현량이 낮아 단일 세포 Iso-Seq로는 isoform을 충분히 읽지 못한다. 심사 전 bioRxiv 원고인 Cao et al. (2025)은 두 가지 기법을 조합한 롱리드 시퀀싱 전략으로 이 문제를 다루었다. 첫 번째 기법은 표적 포획(probe-based capture)이다. NRXN1의 모든 엑손에 상보적인 탐침(probe)을 설계하여 마치 특정 물고기만 무는 미끼처럼 단일 세포 cDNA에서 NRXN1 cDNA만 골라 끌어올린다. 탐침은 A가 T와, G가 C와 짝을 짓는 염기쌍 결합으로 NRXN1 서열에만 붙는다. 이렇게 하면 NRXN1 read의 비율이 포획하지 않을 때보다 36~96배 높아진다. 두 번째 기법은 RACE(rapid amplification of cDNA ends)를 롱리드에 맞게 고친 RACE-seq이다. NRXN1에 붙는 primer와 cDNA 끝의 어댑터에 붙는 primer로 그 사이를 PCR로 증폭해 알려진 서열 조각 하나에서 transcript의 끝까지를 이어 읽는다. 이 방법은 발현량이 아주 낮은 isoform이나 결실 allele에서 나온 비정상 isoform을 잡아내는 데 쓰였다. 두 기법으로 골라낸 cDNA는 롱리드 시퀀싱(Oxford Nanopore 또는 PacBio)으로 읽었다.

표본은 성인 전전두 피질, 태아 신피질(임신 24주와 33주, GW), NRXN1 결실(NRXN1+/–)을 가진 자폐스펙트럼장애 환자 한 명의 사후 소뇌, NRXN1 결실을 가진 조현병 환자의 hiPSC로 만든 피질 오가노이드였다. 탐침 포획 자료를 모두 합쳐 NRXN1 isoform 50개를 찾았고 그 가운데 27개(α 5개, β 5개, γ 5개, 그 밖 12개)는 이미 알려진 것, 23개는 Ensembl에 없는 새 isoform이었다. 더 민감한 RACE-seq로는 α isoform만 103개를 찾았고 그 가운데 57개는 이전에 보고된 것이었다. 6개의 스플라이싱 부위를 모두 조합하면 이론적으로 수천 가지가 가능하지만 이 자료에서 확인된 것은 그보다 훨씬 적었다. 성인 전전두 피질에서는 발달 기원이 같은 interneuron 소집단들이 서로 비슷한 NRXN1 스플라이싱 패턴을 공유하고 다른 기원을 가진 interneuron 소집단과는 뚜렷하게 다른 패턴을 보였다. 내측 신경절융기(MGE)에서 온 Lhx6+ interneuron과 미측 신경절융기(CGE)에서 온 Prox1+ interneuron이 그 예다(기원과 이동 경로는 그림 6-4와 11장). NRXN1의 isoform 선택이 세포의 lineage를 반영하는 셈이다. 태아 신피질과 성인 전전두 피질의 Prox1+ interneuron은 엑손 포함 비율이 매우 비슷했고 연구진은 이를 근거로 NRXN1 스플라이싱이 발달 초기에 정해져 대체로 유지된다고 해석했다. 환자 hiPSC로 만든 피질 오가노이드는 태아 뇌와 성인 뇌의 NRXN1 스플라이싱 양상을 일부 재현했고 결실 allele에서 나온 비정상 isoform은 glia 전구세포와 상층 excitatory neuron(Ex-L2/3)에 많았다. 한편 엑손 9~13이 결실된 자폐스펙트럼장애 환자의 사후 소뇌에서는 결실 allele에서 나온 비정상 isoform이 molecular layer interneuron(MLI1, MLI2)과 astroglia에서 특히 많았으며 granule cell은 정상 isoform을 유지했지만 NRXN1과 결합해 Purkinje cell 시냅스를 만드는 [CBLN1](https://www.genecards.org/cgi-bin/carddisp.pl?gene=CBLN1)의 발현이 감소해 있었다(소뇌 세포는 16장). 하나의 결실이 세포 유형마다 다른 분자 변화를 남겼고 연구진은 이 변화가 소뇌 회로의 시냅스 이상과 관련될 수 있다고 보았다.


# Isoform 복잡성과 신경발달 질환의 접점

Patowary et al. (2024)은 새 isoform 카탈로그로 유전 변이를 다시 주석(reannotation)했다. 연구팀은 자폐스펙트럼장애와 지적장애, 발달장애의 대규모 시퀀싱 연구에서 보고된 비코딩 de novo variant(DNV)를 포함해 환자와 대조군의 변이 272,187개를 Gencode v33에 새 protein-coding isoform을 더한 주석으로 다시 평가했다(DNV의 개념은 19장). 그 결과 전체 변이의 1.24%가 더 심각한 결과를 낼 것으로 다시 분류되었다. 특히 기존에는 인트론에 있다고 여겨졌던 변이들 중 일부가 새 isoform에서는 엑손 영역에 해당하는 것으로 밝혀졌다. 예를 들어 해가 없는(benign) 인트론 변이로 분류되었던 자폐 환자의 DNV 하나는 AKT3의 새 isoform에서는 missense 변이가 되었다. 이 조직에서 찾은 isoform의 72.6%는 Gencode v33에 없었고 그런 transcript 위에 놓인 변이는 기존 주석으로는 영향이 작게 평가될 수 있었다. RBP가 붙는 조절 서열의 변이도 스플라이싱을 바꿀 수 있다. 자폐스펙트럼장애 가족 1,790가구의 전장 유전체를 분석한 연구에서 환자의 비코딩 DNV는 영향받지 않은 형제자매의 것보다 전사 조절과 전사 후 조절을 더 크게 바꿀 것으로 예측되었다(Zhou et al. 2019). 이런 변이는 코딩 서열과 정규 스플라이싱 부위 밖에 있어 영향을 판정하기 어렵고 임상적 의의가 불확실한 변이(variant of uncertain significance, VUS)로 남기 쉽다. VUS는 임상 유전학에서 변이를 나누는 다섯 등급 가운데 병적인지 해가 없는지를 정하지 못한 등급이다(Richards et al. 2015). 쉽게 말해 "이상한 것 같긴 한데 범인인지 확신할 수 없다"는 판정이다. 그러나 해당 변이가 어떤 RBP의 결합 모티프를 파괴하는지, 그리고 그 RBP가 발달 중인 뇌에서 어떤 isoform 프로그램을 조율하는지가 롱리드 기술로 규명된다면 이 VUS들을 질환 기여 변이로 재분류할 수 있는 근거가 마련된다. 롱리드 시퀀싱으로 하나의 유전자가 세포 유형별로, 발달 단계별로, 그리고 질환 상태별로 서로 다른 isoform 구성을 가질 수 있다는 것이 드러났다. 지금까지 이런 차이를 보지 못했던 이유는 숏리드 기술의 한계였다.


# References

Al'Khafaji AM, Smith JT, Garimella KV, Babadi M, Popic V, Sade-Feldman M, Gatzen M, Sarkizova S, Schwartz MA, Blaum EM, Day A, Costello M, Bowers T, Gabriel S, Banks E, Philippakis AA, Boland GM, Blainey PC, Hacohen N. (2023) High-throughput RNA isoform sequencing using programmed cDNA concatenation. *Nature Biotechnology* 42:582–586. doi:10.1038/s41587-023-01815-7

Boutz PL, Stoilov P, Li Q, Lin CH, Chawla G, Ostrow K, Shiue L, Ares M, Black DL. (2007) A post-transcriptional regulatory switch in polypyrimidine tract-binding proteins reprograms alternative splicing in developing neurons. *Genes & Development* 21:1636–1652. doi:10.1101/gad.1558107

Bruel AL, Vulto-vanSilfhout AT, Bilan F, Le Guyader G, Gilbert-Dussardier B, Le Guillou X, et al. (2025) Heterozygous *CELF4* variants in the N-term region crucial for the RNA-binding activity lead to neurodevelopmental disorder and obesity. *European Journal of Human Genetics* 33:852–859. doi:10.1038/s41431-025-01809-w

Cao L, Fan Y, Ghorbani S, Mariani J, Zhang Y, Fernando MB, Bendl J, Fullard J, Ramos SI, Mead EA, Hall NAL, Deikus G, Beaumont KG, Zhu B, Ma S, Sebra R, Tsankova N, Roussos P, Brennand KJ, Fang G. (2025) Cell-type-resolved *NRXN1* isoforms in human brain and hiPSC cortical organoids. *bioRxiv* 2025.11.11.687875. doi:10.1101/2025.11.11.687875

Cosemans N, Vandenhove L, Vogels A, Devriendt K, Van Esch H, Van Buggenhout G, et al. (2020) The clinical relevance of intragenic *NRXN1* deletions. *Journal of Medical Genetics* 57:347–355. doi:10.1136/jmedgenet-2019-106448

Darnell JC, Van Driesche SJ, Zhang C, Hung KYS, Mele A, Fraser CE, Stone EF, Chen C, Fak JJ, Chi SW, Licatalosi DD, Richter JD, Darnell RB. (2011) FMRP stalls ribosomal translocation on mRNAs linked to synaptic function and autism. *Cell* 146:247–261. doi:10.1016/j.cell.2011.06.013

Jeong J, Yoo HJ, An JY, Jeong S. (2025) Dysregulated RNA-binding proteins and alternative splicing: Emerging roles in autism spectrum disorder. *Molecules and Cells* 48:100237. doi:10.1016/j.mocell.2025.100237

Kovaka S, Ou S, Jenike KM, Schatz MC. (2023) Approaching complete genomes, transcriptomes and epi-omes with accurate long-read sequencing. *Nature Methods* 20:12–16. doi:10.1038/s41592-022-01716-8

Lee JA, Damianov A, Lin CH, Fontes M, Parikshak NN, Anderson ES, Geschwind DH, Black DL, Martin KC. (2016) Cytoplasmic Rbfox1 regulates the expression of synaptic and autism-related genes. *Neuron* 89:113–128. doi:10.1016/j.neuron.2015.11.025

Liang L, Fazel Darbandi S, Pochareddy S, Gulden FO, Gilson MC, Sheppard BK, Sahagun A, An JY, Werling DM, Rubenstein JLR, Sestan N, Bender KJ, Sanders SJ. (2021) Developmental dynamics of voltage-gated sodium channel isoform expression in the human and mouse brain. *Genome Medicine* 13:135. doi:10.1186/s13073-021-00949-0

Logsdon GA, Vollger MR, Eichler EE. (2020) Long-read human genome sequencing and its applications. *Nature Reviews Genetics* 21:597–614. doi:10.1038/s41576-020-0236-x

Lu X, Ni P, Suarez-Meade P, Ma Y, Forrest EN, Wang G, Wang Y, Quiñones-Hinojosa A, Gerstein M, Jiang YH. (2024) Transcriptional determinism and stochasticity contribute to the complexity of autism-associated SHANK family genes. *Cell Reports* 43:114376. doi:10.1016/j.celrep.2024.114376

Patowary A, Zhang P, Jops C, Vuong CK, Ge X, Hou K, Kim M, Gong N, Margolis M, Vo D, Wang X, Liu C, Pasaniuc B, Li JJ, Gandal MJ, de la Torre-Ubieta L. (2024) Developmental isoform diversity in the human neocortex informs neuropsychiatric risk mechanisms. *Science* 384:eadh7688. doi:10.1126/science.adh7688

Richards S, Aziz N, Bale S, Bick D, Das S, Gastier-Foster J, Grody WW, Hegde M, Lyon E, Spector E, Voelkerding K, Rehm HL. (2015) Standards and guidelines for the interpretation of sequence variants: a joint consensus recommendation of the American College of Medical Genetics and Genomics and the Association for Molecular Pathology. *Genetics in Medicine* 17:405–424. doi:10.1038/gim.2015.30

Stark R, Grzelak M, Hadfield J. (2019) RNA sequencing: the teenage years. *Nature Reviews Genetics* 20:631–656. doi:10.1038/s41576-019-0150-2

Vuong CK, Black DL, Zheng S. (2016) The neurogenetics of alternative splicing. *Nature Reviews Neuroscience* 17:265–281. doi:10.1038/nrn.2016.27

Wenger AM, Peluso P, Rowell WJ, Chang PC, Hall RJ, Concepcion GT, Ebler J, Fungtammasan A, Kolesnikov A, Olson ND, Töpfer A, Alonge M, Mahmoud M, Qian Y, Chin CS, Phillippy AM, Schatz MC, Myers G, DePristo MA, Ruan J, Marschall T, Sedlazeck FJ, Zook JM, Li H, Koren S, Carroll A, Rank DR, Hunkapiller MW. (2019) Accurate circular consensus long-read sequencing improves variant detection and assembly of a human genome. *Nature Biotechnology* 37:1155–1162. doi:10.1038/s41587-019-0217-9

Zhou J, Park CY, Theesfeld CL, Wong AK, Yuan Y, Scheckel C, Fak JJ, Funk J, Yao K, Tajima Y, Packer A, Darnell RB, Troyanskaya OG. (2019) Whole-genome deep-learning analysis identifies contribution of noncoding mutations to autism risk. *Nature Genetics* 51:973–980. doi:10.1038/s41588-019-0420-0


---

> **주요 용어 안내**
>
> **롱리드 시퀀싱(long-read sequencing)**: PacBio HiFi나 Oxford Nanopore 기술을 이용하여 수천~수만 염기 길이의 DNA나 RNA(또는 RNA에서 만든 cDNA)를 한 분자씩 읽는 방법. 숏리드 시퀀싱으로는 보기 어려웠던 isoform 다양성과 구조적 변이를 분석할 수 있다.
>
> **Isoform**: 같은 유전자에서 alternative splicing으로 만들어지는 서로 다른 형태의 RNA나 단백질. 임신 중기 인간 신피질의 롱리드 자료에서 214,516개의 isoform이 확인되었으며 그 가운데 72.6%는 Gencode v33에 없던 것이다.
