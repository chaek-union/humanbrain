# Chapter 18. 뇌의 유전자 네트워크

오래된 유전학 교과서에는 이런 그림이 자주 등장한다. 유전자 A가 있고 그 유전자로부터 단백질 A가 만들어지고 단백질 A가 어떤 특정한 기능을 담당한다. 단순하고 깔끔하다. 그런데 뇌에서는 이 그림이 거의 통하지 않는다. 860억 개의 뉴런(Azevedo et al., 2009)이 있고 대뇌 신피질에만 약 150조 개의 시냅스(Pakkenberg et al., 2003)가 있는 이 구조가 단순한 일대일 대응을 따른다면 그것이 오히려 이상한 일이다. 뇌에서 유전자는 언제나 다른 유전자들과 함께, 세포의 맥락 안에서, 발달의 특정 시점에, 특정 신호에 응답하면서 작동한다. 이렇게 함께 작동하는 유전자들의 관계가 유전자 네트워크(gene network)다. 우리는 이미 일상적인 곳에서 네트워크가 작동하는 방식을 안다. 도시의 교통망을 생각해보자. 특정 도로 하나가 막히면 우회 차량이 인접 도로로 몰리고 그 도로가 막히면 또 다른 경로로 파급이 일어난다. 잘 설계된 네트워크는 단일 지점의 장애에 견고하지만 허브, 즉 많은 연결이 집중된 핵심 노드가 고장나면 전체 망이 기능을 잃는다. 유전자 네트워크도 마찬가지다. 한 유전자가 어떤 다른 유전자들과 함께 조절되고 어떤 단백질들과 물리적으로 상호작용하며 어떤 조절 루프 안에 들어 있느냐가 그 유전자의 기능을 결정한다. 자폐스펙트럼장애(autism spectrum disorder), 조현병, 지적장애 같은 신경발달 질환들은 수백 개의 서로 다른 유전자에서 비롯된다. 왜 그렇게 많은 서로 다른 유전자들이 결국 비슷한 임상적 표현형으로 이어지는가? 서로 다른 유전자들이 같은 네트워크 안에 속해 있다면 그 네트워크의 어느 지점이 교란되더라도 비슷한 결과가 초래될 수 있다. 이 아이디어를 기능적 수렴(functional convergence)이라 부르며 이 책의 4부 전체가 이 개념을 중심으로 전개된다. 하나의 유전자가 여러 세포 과정과 임상 표현형으로 영향을 퍼뜨리는 반대 방향의 현상은 다면발현(pleiotropy)이며 두 개념의 관계는 [Chapter 21](chapter21.md)에서 다룬다. 이 장의 이야기는 유전자 네트워크를 어떻게 정의하고 측정하는가의 질문에서 시작된다.


# 유전자 co-expression network

Co-expression은 여러 조직 표본에 걸쳐 두 유전자의 발현 수준이 함께 오르내리는 현상이고 발현 패턴이 높게 상관된 유전자들을 묶은 것이 co-expression 모듈이다. 이 모듈을 찾는 WGCNA(weighted gene co-expression network analysis, Zhang & Horvath, 2005)의 단계와 이 방법을 Kang et al. (2011, [Chapter 2](../part1/chapter2.md))의 인간 뇌 발달 전사체에 적용한 결과는 Part 1의 [Chapter 4](../part1/chapter4.md)에서 보았다(WGCNA의 단계는 그림 4-1, 발달 시기별 모듈은 그림 4-2). 같은 모듈의 유전자들은 같은 전사인자(transcription factor)의 조절을 받거나 같은 세포 유형에서 발현되어 함께 오르내릴 수 있고(그림 4-4) 이 장에서는 이 방법을 자폐스펙트럼장애 사후 뇌에 적용한 결과를 살펴본다.


# 자폐스펙트럼장애 사후 뇌에서 발견된 수렴

자폐스펙트럼장애 사후 뇌의 전사체에서 서로 다른 환자의 분자 이상이 공통된 유전자와 경로로 모인다는 결과는 2011년에 처음 보고되었다(Voineagu et al., 2011). 이 연구는 자폐스펙트럼장애 환자와 대조군의 사후 뇌 조직(postmortem brain tissue)에 WGCNA를 적용하여 분자적 수렴 경로를 체계적으로 분석했다. 사후 조직 연구의 어려움은 [Chapter 1](../part1/chapter1.md)(그림 1-3)에서 이미 다루었다. RNA는 사망 직후부터 분해되기 시작하고 기증자마다 나이, 사인, 투약력이 다르며 대규모 코호트를 구성하기 어렵다. 이 연구에서는 자폐스펙트럼장애 19명과 대조군 17명의 사후 뇌에서 전전두 피질(prefrontal cortex, BA9), 측두 피질(상측두이랑(superior temporal gyrus) BA41/42 또는 BA22), 소뇌 충부(cerebellar vermis)를 얻어 Illumina 마이크로어레이로 전사체를 분석했다. 품질 기준을 통과한 표본은 피질 58개(자폐 29개, 대조군 29개)와 소뇌 21개(자폐 11개, 대조군 10개)였다. 연구의 첫 번째 질문은 단순했다. 자폐스펙트럼장애 뇌와 대조군 뇌 사이에 어떤 유전자들이 다르게 발현되는가? 분석 결과 피질에서는 444개의 유전자가 유의하게 차이를 보였고(false discovery rate, FDR < 0.05, 발현 차이 1.3배 이상) 소뇌에서는 2개뿐이었다. 전전두 피질과 측두 피질을 따로 분석하면 differentially expressed gene(DEG)에 해당하는 탐침(probe)이 각각 146개와 135개였고 그중 40개가 겹쳤다(P = 4.2 × 10⁻⁴⁴). 이 P값은 두 영역의 DEG 목록이 서로 무관하다는 null hypothesis(귀무가설) 아래에서 이만큼 또는 이보다 많이 겹칠 확률이 약 10⁻⁴⁴라는 뜻이다. 자폐스펙트럼장애를 가진 개인들은 서로 다른 유전 변이(genetic variant)를 지니고 있을 텐데도 대부분의 자폐 피질 표본에서는 같은 유전자들이 같은 방향으로 바뀌어 있었다. 유전적 원인이 다양하더라도 그 결과로 나타나는 분자적 패턴은 수렴한다.

자폐 표본과 대조군 표본 전체로 co-expression network를 만들자 질환 상태와 상관이 높고 나이, 성별, 투약 같은 교란 변수와는 관련이 없는 모듈 두 개가 나왔다. 첫 번째 모듈인 M12는 뉴런 표지 유전자가 많은 신경세포(neuronal) 모듈로 시냅스 기능, 소포 수송, 뉴런 돌기에 관련된 유전자들이 풍부했다. M12의 module eigengene은 자폐 표본에서 낮았으므로 이 모듈에 포함된 유전자들은 자폐스펙트럼장애 환자에서 발현이 낮아져 있었다. M12의 유전자에는 자폐스펙트럼장애 전장 유전체 연관 분석(genome-wide association study, GWAS)의 연관 신호가 많았다(P = 5 × 10⁻⁴). 이 검정에는 앞서 발표된 AGRE 코호트의 자폐 GWAS 자료를 썼다. 연구진은 이 결과를 M12 유전자가 자폐스펙트럼장애에 원인으로 관여한다는 독립된 근거로 보았다. 두 번째 모듈인 M16은 astrocyte(성상세포) 표지, 활성화된 microglia(미세아교세포)의 표지, 면역과 염증 반응 유전자가 많은 면역 및 글리아(immune/glial) 모듈로 자폐스펙트럼장애에서 발현이 높아져 있었다. 그런데 이 모듈은 GWAS 신호와 유의한 관련이 없었다(P = 0.95). 이 자료에서는 면역 유전자의 상향에 common variant가 함께 관여한다는 근거가 나오지 않았고 연구진은 면역 변화가 이차적 현상이거나 환경 요인에서 비롯되었을 가능성이 크다고 해석했다.

벌크 조직에서는 신경 모듈의 감소가 뉴런의 비율이 줄어서 생긴 것인지 뉴런 안에서 유전자 발현이 줄어서 생긴 것인지 가려내기 어렵다(그림 4-4c). 이 질문은 세포 유형마다 발현을 따로 재는 단일 핵 RNA 시퀀싱(single-nucleus RNA sequencing, snRNA-seq)으로 다룰 수 있다. 자폐스펙트럼장애 15명과 대조군 16명의 전전두 피질(PFC)과 전대상 피질(anterior cingulate cortex, ACC)에서 얻은 사후 표본 41개에 snRNA-seq를 적용하자 핵 104,559개(대조군 52,556개, 자폐 52,003개)의 발현 프로필이 나왔다(Velmeshev et al., 2019). 기증자는 4~22세였고 자폐스펙트럼장애 기증자 가운데 지적장애 진단을 받은 사람은 없었으며 절반은 발작 병력이 있었다. 핵들은 excitatory neuron(흥분성 뉴런)과 interneuron의 아형, astrocyte를 포함한 17개 세포 유형으로 나뉘었고 세포 비율에서는 자폐 표본에 protoplasmic astrocyte가 상대적으로 많았다. 세포 유형마다 자폐와 대조군을 비교하자 DEG 513개가 나왔고 그 79%(407개)는 한 세포 유형에서만 달라졌다. 세포 수를 같게 맞추어 비교하면 DEG가 가장 많은 세포는 2/3층(L2/3) excitatory neuron이었고 L4 excitatory neuron과 microglia가 뒤를 이었다. 뉴런에서 크게 달라진 유전자는 L2/3 excitatory neuron과 VIP(vasoactive intestinal polypeptide)를 발현하는 interneuron에서 발현이 줄었고 뉴런이 아닌 세포에서 크게 달라진 유전자는 protoplasmic astrocyte와 microglia에서 발현이 늘었다. L2/3과 L4 뉴런에서 달라진 유전자에는 *STX1A*, *SYN2*, *NRXN1* 같은 시냅스 유전자와 *TCF25*, *SOX5* 같은 전사인자, *RBFOX3*가 있었고 VIP interneuron에서는 *TCF25*, *AHI1*, *RAB3A*의 발현이 줄었다. 513개 DEG 가운데 75개는 SFARI 데이터베이스에 자폐 연관 유전자로 올라 있었다. ADI-R(Autism Diagnostic Interview–Revised) 점수로 잰 임상 심각도를 가장 잘 예측한 것은 L2/3 뉴런과 microglia의 발현 변화였다. 산발성 뇌전증 환자의 표본과 비교하면 자폐에서 찾은 세포 유형별 변화 가운데 뇌전증과 겹친 것은 10%뿐이었다. 연구진은 이 결과를 상층 피질 회로의 발달과 시냅스 신호 이상, 그리고 microglia와 protoplasmic astrocyte의 상태 변화로 해석했다.


# 지역 패턴의 소실

자폐스펙트럼장애 뇌에서는 전전두 피질과 측두 피질 사이의 유전자 발현 차이도 줄어 있었다(Voineagu et al., 2011). 정상 발달 뇌에서는 전전두 피질과 측두 피질이 서로 다른 유전자 발현 패턴을 지니고 있어서 두 영역의 전사체를 비교하면 수백 개의 유전자에서 차이를 볼 수 있다(태아 피질의 전두-측두 구배는 [Chapter 3](../part1/chapter3.md)의 그림 3-4). 이 차이가 두 영역의 서로 다른 기능, 서로 다른 세포 구성, 서로 다른 회로를 뒷받침한다. 자폐스펙트럼장애 뇌에서는 두 영역의 발현이 서로 비슷해져 있었다. 두 영역의 표본이 모두 있는 대조군 13명에서는 BA9와 BA41 사이에 174개 유전자의 발현이 달랐지만(FDR < 1%) 같은 비교를 한 자폐 13명에서는 하나도 없었다. 기준을 FDR 5%로 낮추어도 대조군에서는 500개가 넘는 유전자가 달랐고 자폐에서는 8개뿐이었다. 뇌 영역들이 고유한 분자적 정체성을 부분적으로 잃고 있는 셈이다. 영역 간 유전자 발현 차이가 희미해졌다는 발견은 피질의 발달 패턴 형성(developmental patterning)에 이상이 있을 가능성을 가리킨다. 대조군에서 두 영역을 가르는 유전자는 발달 중인 태아 뇌에서 두 영역을 가르는 유전자와 많이 겹쳤으므로(P = 5.8 × 10⁻⁹) 자폐스펙트럼장애 뇌에서 사라진 차이의 상당수는 태아기부터 있던 차이다. 물론 사후 조직 연구에서는 관찰된 차이가 자폐스펙트럼장애의 원인인지 결과인지 구분하기 어렵다는 근본적인 한계가 있다. 그러나 전사체의 광범위한 변화는 네트워크 전체가 다르게 작동하고 있음을 말해준다. 자폐 48명과 대조군 49명의 표본 251개를 RNA-seq로 잰 더 큰 연구에서도 이 결과가 재현되어 전두와 측두 피질 사이에 발현이 다른 유전자는 대조군 551개, 자폐 51개였다(Parikshak et al., 2016). 특발성 자폐 49명과 대조군 54명의 11개 피질 영역에서 얻은 표본 725개를 본 연구에서는 영역 사이 발현 차이의 감소가 전두-측두 쌍에 그치지 않았고 permutation test로 유의하게 줄어든 영역 쌍 10개 가운데 9개에 일차 시각 피질(BA17)이나 두정 피질(BA39/40)이 들어 있었다(Gandal et al., 2022).

M12의 hub gene 가운데 하나는 *RBFOX1*(옛 이름 *A2BP1*)이었다. RBFOX1은 뉴런과 근육에서 alternative splicing(대체 스플라이싱)을 조절하는 RNA 결합 단백질(RNA-binding protein)이다. Alternative splicing이란 같은 유전자 하나에서 여러 종류의 서로 다른 단백질을 만들어낼 수 있는 과정이다. 비유하면 하나의 레고 박스에 들어있는 부품들을 배치 방법에 따라 자동차로도, 비행기로도 만들 수 있는 셈이다. RBFOX1의 양이 달라지면 RBFOX1이 조절하는 여러 엑손의 포함 비율이 함께 달라질 수 있다. 몇몇 자폐 표본에서 *RBFOX1*의 발현이 낮았으므로 연구진은 *RBFOX1* 발현이 크게 줄어든 자폐 표본 3개(정량 RT-PCR로 평균 5.9배 감소)와 *RBFOX1*이 평균 수준인 대조군 표본 3개를 RNA-seq로 비교했다. 그 결과 alternative splicing이 유의하게 달라진 사건 212개를 찾았고 그중 36개는 RBFOX1과 RBFOX2의 표적으로 예측된 엑손이었다(예측 표적 176개 중 36개, P = 2.2 × 10⁻¹⁶). 자폐 표본에서 건너뛰기(skipping)가 늘어난 엑손은 바로 뒤 인트론에 RBFOX1 결합 서열이 많았다(P = 1.09 × 10⁻⁷). 이 방향은 생쥐 뇌에서 Rbfox 단백질이 RNA에 붙는 자리를 조사한 연구와 맞는다. Rbfox가 엑손 바로 뒤 인트론에 붙으면 그 엑손이 mRNA에 들어가고 앞 인트론이나 엑손 안에 붙으면 빠졌다(Weyn-Vanhentenryck et al., 2014). RT-PCR로 확인한 splicing 변화는 *RBFOX1* 발현이 낮은 다른 자폐 3명에서도 나타났다. *RBFOX1*은 이 연구 이전에 자폐스펙트럼장애와 연관이 보고된 유일한 splicing 인자였고 이 연구의 자폐 표본에서 관찰된 것은 *RBFOX1*의 발현 감소와 그에 따른 splicing 변화였다. Splicing 조절 인자 하나의 양이 바뀌면 많은 표적 유전자의 splicing이 함께 달라질 수 있다. RNA-seq 결과는 co-expression 분석이 찾은 유전자 기능군을 뒷받침했고 연구진은 전사와 splicing 조절의 이상을 자폐 뇌에서 뉴런 기능이 흐트러지는 기전으로 제시했다.


# 시냅스 네트워크, 전사 조절 네트워크, 크로마틴 리모델링 네트워크

자폐스펙트럼장애 위험 유전자는 시냅스 기능, 전사와 splicing 조절, 크로마틴 리모델링(chromatin remodeling)의 세 경로에 모인다(De Rubeis et al., 2014). 시냅스 쪽에는 [SHANK2](https://www.genecards.org/cgi-bin/carddisp.pl?gene=SHANK2), [SHANK3](https://www.genecards.org/cgi-bin/carddisp.pl?gene=SHANK3), [SYNGAP1](https://www.genecards.org/cgi-bin/carddisp.pl?gene=SYNGAP1), [NRXN1](https://www.genecards.org/cgi-bin/carddisp.pl?gene=NRXN1), [NLGN3](https://www.genecards.org/cgi-bin/carddisp.pl?gene=NLGN3), [NLGN4X](https://www.genecards.org/cgi-bin/carddisp.pl?gene=NLGN4X), 전사 조절 쪽에는 [TBR1](https://www.genecards.org/cgi-bin/carddisp.pl?gene=TBR1), [FOXP1](https://www.genecards.org/cgi-bin/carddisp.pl?gene=FOXP1), [ADNP](https://www.genecards.org/cgi-bin/carddisp.pl?gene=ADNP), 크로마틴 쪽에는 [CHD8](https://www.genecards.org/cgi-bin/carddisp.pl?gene=CHD8), [ARID1B](https://www.genecards.org/cgi-bin/carddisp.pl?gene=ARID1B), [KDM5C](https://www.genecards.org/cgi-bin/carddisp.pl?gene=KDM5C), [SETD5](https://www.genecards.org/cgi-bin/carddisp.pl?gene=SETD5) 같은 유전자가 있다(De Rubeis et al., 2014; Satterstrom et al., 2020; Jamain et al., 2003; Hamdan et al., 2010; Adegbola et al., 2008). 이 분류를 만든 엑솜 시퀀싱 자료와 세 경로에서 이 유전자들이 하는 일은 [Chapter 19](chapter19.md)에서 다룬다.


# 네트워크 전체를 흔드는 하나의 유전자 변이

자폐스펙트럼장애의 유전적 원인은 수백 개의 유전자에 흩어져 있다. 네트워크 관점에서는 서로 다른 위험 유전자들이 같은 네트워크 안에 속해 있으므로 네트워크의 어느 노드(node)에 타격이 가해지든 그 네트워크의 기능이 비슷하게 저해된다고 본다. 이 논리를 엑솜 시퀀싱 자료로 시험한 연구와 공통 경로를 표적하는 치료의 가능성은 [Chapter 19](chapter19.md)에서 다룬다.


# 네트워크 발굴의 방법론적 전제

네트워크 분석이 기능적 수렴을 찾아낼 수 있는 것은 몇 가지 전제 덕분이다. 출발점에는 유전좌위 이질성(locus heterogeneity)과 경로 동질성(pathway homogeneity)이라는 전제가 놓여 있다. 수백 개의 서로 다른 변이가 각기 다른 유전자에서 발생하더라도 그 유전자들이 속한 생물학적 경로는 같다는 것이다. 이 전제 없이는 네트워크 분석 자체가 성립하지 않는다. 만약 수백 개의 유전자들이 서로 아무런 관계도 없는 경로들에 흩어져 있다면 그것들을 묶을 네트워크는 존재하지 않는다. 이 전제가 실제로 성립하는지는 자료로 확인해야 하는 문제이고 [Chapter 19](chapter19.md)와 [Chapter 20](chapter20.md)의 연구들이 이 질문을 다룬다. 두 번째 핵심 전제는 co-expression이 공유된 기능이나 조절을 반영한다는 것이다. 동일한 세포 유형과 발달 시점에서 상관 발현되는 유전자들은 같은 전사인자에 의해 조절되거나 같은 단백질 복합체를 구성하거나 같은 생물학적 과정에 참여한다는 추론이다. 상관관계가 인과관계는 아니다. 그러나 발현이 강하게 상관된 유전자들의 프로모터에는 같은 전사인자가 결합할 가능성이 더 높고 이 관계는 상관이 아주 높을 때에만 뚜렷하다(Allocco et al., 2004). Co-expression 모듈이 생물학적 실체를 포착한다는 이 전제가 없다면 WGCNA나 seed 유전자 기반 co-expression 분석 같은 방법들은 의미 없는 통계 연습에 불과해진다. 앞에서 본 Voineagu et al. (2011)의 모듈이 이 전제를 뒷받침하는 사례다. Co-expression 모듈 안의 유전자들을 기능적으로 분류했을 때 시냅스 기능과 면역 반응이라는 일관된 생물학적 주제가 나타났다. 세 번째 전제는 단백질 상호작용이 기능적 상호의존성을 반영한다는 것이다. 물리적으로 상호작용하는 단백질들은 같은 복합체나 경로에 속하며 그 단백질들 중 하나를 교란하면 복합체 전체가 영향을 받는다. 단백질-단백질 상호작용(protein-protein interaction, PPI) 네트워크를 이용하는 분석 방법들이 이 전제에 의존한다. PPI 데이터베이스는 연구가 많이 이루어진 단백질에 편향되어 있고 상호작용이 아직 보고되지 않은 단백질도 많다(Schaefer et al., 2015). 이런 한계 속에서도 자폐스펙트럼장애 가족의 엑솜을 시퀀싱한 연구에서는 단백질을 가장 심하게 손상하는 de novo variant 126개 가운데 49개(39%)가 서로 촘촘히 연결된 β-catenin과 크로마틴 리모델링 단백질 네트워크에 속했다(O'Roak et al., 2012). 이 전제들 위에서 서로 다른 유전자의 rare variant가 시냅스 기능, 전사와 splicing 조절, 크로마틴 리모델링이라는 공통 경로에 모인다는 결과가 보고되었다(De Rubeis et al., 2014).

---

References

Voineagu, I., Wang, X., Johnston, P., Lowe, J. K., Tian, Y., Horvath, S., ... & Geschwind, D. H. (2011). Transcriptomic analysis of autistic brain reveals convergent molecular pathology. *Nature*, 474(7351), 380–384. doi:10.1038/nature10110

Kang, H. J., Kawasawa, Y. I., Cheng, F., Zhu, Y., Xu, X., Li, M., ... & Šestan, N. (2011). Spatio-temporal transcriptome of the human brain. *Nature*, 478(7370), 483–489. doi:10.1038/nature10523

Zhang, B., & Horvath, S. (2005). A general framework for weighted gene co-expression network analysis. *Statistical Applications in Genetics and Molecular Biology*, 4(1). doi:10.2202/1544-6115.1128

De Rubeis, S., He, X., Goldberg, A. P., Poultney, C. S., Samocha, K., Cicek, A. E., ... & Buxbaum, J. D. (2014). Synaptic, transcriptional and chromatin genes disrupted in autism. *Nature*, 515(7526), 209–215. doi:10.1038/nature13772

Velmeshev, D., Schirmer, L., Jung, D., Haeussler, M., Perez, Y., Mayer, S., ... & Kriegstein, A. R. (2019). Single-cell genomics identifies cell type–specific molecular changes in autism. *Science*, 364(6441), 685–689. doi:10.1126/science.aav8130

Weyn-Vanhentenryck, S. M., Mele, A., Yan, Q., Sun, S., Farny, N., Zhang, Z., ... & Zhang, C. (2014). HITS-CLIP and integrative modeling define the Rbfox splicing-regulatory network linked to brain development and autism. *Cell Reports*, 6(6), 1139–1152. doi:10.1016/j.celrep.2014.02.005

Parikshak, N. N., Swarup, V., Belgard, T. G., Irimia, M., Ramaswami, G., Gandal, M. J., ... & Geschwind, D. H. (2016). Genome-wide changes in lncRNA, splicing, and regional gene expression patterns in autism. *Nature*, 540(7633), 423–427. doi:10.1038/nature20612

Gandal, M. J., Haney, J. R., Wamsley, B., Yap, C. X., Parhami, S., Emani, P. S., ... & Geschwind, D. H. (2022). Broad transcriptomic dysregulation occurs across the cerebral cortex in ASD. *Nature*, 611(7936), 532–539. doi:10.1038/s41586-022-05377-7

Azevedo, F. A. C., Carvalho, L. R. B., Grinberg, L. T., Farfel, J. M., Ferretti, R. E. L., Leite, R. E. P., ... & Herculano-Houzel, S. (2009). Equal numbers of neuronal and nonneuronal cells make the human brain an isometrically scaled-up primate brain. *Journal of Comparative Neurology*, 513(5), 532–541. doi:10.1002/cne.21974

Pakkenberg, B., Pelvig, D., Marner, L., Bundgaard, M. J., Gundersen, H. J. G., Nyengaard, J. R., & Regeur, L. (2003). Aging and the human neocortex. *Experimental Gerontology*, 38(1-2), 95–99. doi:10.1016/s0531-5565(02)00151-1

Satterstrom, F. K., Kosmicki, J. A., Wang, J., Breen, M. S., De Rubeis, S., An, J.-Y., ... & Buxbaum, J. D. (2020). Large-scale exome sequencing study implicates both developmental and functional changes in the neurobiology of autism. *Cell*, 180(3), 568–584.e23. doi:10.1016/j.cell.2019.12.036

Jamain, S., Quach, H., Betancur, C., Råstam, M., Colineaux, C., Gillberg, I. C., ... & Bourgeron, T. (2003). Mutations of the X-linked genes encoding neuroligins NLGN3 and NLGN4 are associated with autism. *Nature Genetics*, 34(1), 27–29. doi:10.1038/ng1136

Hamdan, F. F., Daoud, H., Rochefort, D., Piton, A., Gauthier, J., Langlois, M., ... & Michaud, J. L. (2010). De novo mutations in FOXP1 in cases with intellectual disability, autism, and language impairment. *American Journal of Human Genetics*, 87(5), 671–678. doi:10.1016/j.ajhg.2010.09.017

Adegbola, A., Gao, H., Sommer, S., & Browning, M. (2008). A novel mutation in JARID1C/SMCX in a patient with autism spectrum disorder (ASD). *American Journal of Medical Genetics Part A*, 146A(4), 505–511. doi:10.1002/ajmg.a.32142

Allocco, D. J., Kohane, I. S., & Butte, A. J. (2004). Quantifying the relationship between co-expression, co-regulation and gene function. *BMC Bioinformatics*, 5, 18. doi:10.1186/1471-2105-5-18

Schaefer, M. H., Serrano, L., & Andrade-Navarro, M. A. (2015). Correcting for the study bias associated with protein–protein interaction measurements reveals differences between protein degree distributions from different cancer types. *Frontiers in Genetics*, 6, 260. doi:10.3389/fgene.2015.00260

O'Roak, B. J., Vives, L., Girirajan, S., Karakoc, E., Krumm, N., Coe, B. P., ... & Eichler, E. E. (2012). Sporadic autism exomes reveal a highly interconnected protein network of de novo mutations. *Nature*, 485(7397), 246–250. doi:10.1038/nature10989

Acuna-Hidalgo, R., Veltman, J. A., & Hoischen, A. (2016). New insights into the generation and role of de novo mutations in health and disease. *Genome Biology*, 17, 241. doi:10.1186/s13059-016-1110-1


---

> **주요 용어 안내**
>
> **기능적 수렴(functional convergence)**: 수백 개의 서로 다른 위험 유전자가 결국 공통된 분자 경로나 세포 과정으로 모이는 현상. 서로 다른 유전변이가 비슷한 표현형을 만들어내는 이유를 설명하는 핵심 개념이다.
>
> **de novo variant(DNV)**: 부모에게는 없고 자녀에게서 처음 나타나는 유전변이. 부모의 생식세포가 만들어지는 과정이나 수정 뒤에 새로 생기며(Acuna-Hidalgo et al., 2016) 신경발달 질환의 주요 유전적 원인 중 하나다.
>
> **크로마틴 리모델링(chromatin remodeling)**: DNA가 히스톤 단백질에 감긴 구조를 풀거나 조이는 과정. CHD8, ARID1B 같은 크로마틴 리모델링 유전자의 유전변이가 자폐스펙트럼장애에서 빈번하게 발견된다.
>
> **단백질-단백질 상호작용 네트워크(PPI network)**: 세포 안에서 단백질들이 물리적으로 결합하거나 신호를 주고받는 관계를 지도로 나타낸 것. 서로 다른 위험 유전자들이 같은 네트워크 안에 있는지를 확인하는 데 쓰인다.
