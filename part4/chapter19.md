# Chapter 19. 유전적 이질성과 기능적 수렴

이 챕터를 시작하기 전에 하나의 사고 실험을 해보자. 어느 도시에 같은 증상을 가진 환자들이 수백 명 모였다고 가정하자. 그들 모두 비슷한 어려움을 겪지만 각자가 왜 그 상태가 됐는지를 들여다보면 각각의 이유가 다르다. 어떤 사람은 뇌의 특정 영역에 가해진 초기 손상 때문이고 어떤 사람은 발달 시기에 특정 호르몬이 제대로 조절되지 않았기 때문이며 어떤 사람은 어릴 때 특정 회로가 형성되는 방식에 미묘한 차이가 있었기 때문이다. 원인은 제각각이지만 결과는 비슷하다. 신경발달 질환, 특히 자폐스펙트럼장애(autism spectrum disorder)가 정확히 이런 상황이다. 유전학에서는 이런 상황을 유전적 이질성(genetic heterogeneity)이라고 부른다. 유전적 이질성이란 같은 표현형(phenotype)을 보이는 개인들이 서로 다른 유전 변이(genetic variant)를 가지는 현상을 말한다. 변이(variant)와 유전자(gene)는 다른 개념이다. 유전자는 특정 단백질이나 기능적 RNA를 코딩하는 DNA의 기능적 단위다. 반면 유전 변이는 그 유전자의 DNA 서열에서 발생하는 특정한 차이, 즉 단일 염기의 치환이거나 짧은 서열의 insertion이나 deletion(indel)이거나 더 큰 규모의 copy number variant(CNV)일 수 있다. 하나의 유전자에서 여러 가지 서로 다른 유전 변이가 발생할 수 있고 그것들이 각각 서로 다른 효과를 낼 수 있다. 유전 변이가 DNA 서열의 차이라면 유전자는 그 차이가 일어나는 문맥이다. 변이와 유전자의 구분은 자폐스펙트럼장애의 유전적 조성을 이해하는 데 핵심적인 개념이다.

자폐스펙트럼장애의 유전적 이질성은 극단적이다. 현재까지 수백 개의 유전자가 자폐스펙트럼장애 위험과 연관된 것으로 보고되었다. 부모에게 없던 변이가 자녀에게서 새로 생긴 de novo variant(DNV)의 자료로 추산한 위험 유전자 수는 약 370개(Iossifov et al. 2012)에서 1,034개(Sanders et al. 2012, confidence interval이 넓다)까지 연구마다 달랐다. 자폐스펙트럼장애는 하나의 임상 질환이 아니라 수십, 어쩌면 수백 가지 유전 질환이 행동으로 드러난 모습이라는 주장도 있다(Betancur 2011). 이 관점에서 보면 "자폐스펙트럼장애"라는 단일 진단 범주는 비슷한 증상을 묶어 놓은 임상적 편의의 산물일 수도 있다. 수백 개의 서로 다른 유전자들이 관여하지만 그 유전자들이 속한 네트워크와 경로는 일관되게 수렴한다는 것이 대규모 유전체 연구들을 통해 점점 더 잘 드러났다. 다만 "위험 유전자"라는 표현을 운명처럼 읽어서는 안 된다. 질환 위험과 연관된 유전 변이는 발달 과정의 확률과 경로를 바꿀 수 있지만 임상 진단은 행동, 발달력, 환경, 다른 유전적 배경이 함께 얽힌 결과다. 이 장에서 다루는 유전학은 매우 다양한 출발점들이 어떻게 몇 가지 생물학적 경로로 모이는지를 이해하려는 시도다.


# 엑솜 시퀀싱이 밝힌 de novo variant의 수렴

기능적 수렴(functional convergence)의 증거가 본격적으로 드러나기 시작한 것은 2012년이다. 이 해에 자폐스펙트럼장애의 유전적 조성을 다룬 논문 네 편이 거의 동시에 출판되었다. 2012년 4월, Nature에 세 편의 엑솜 시퀀싱(whole-exome sequencing) 논문이 같은 날 나란히 실렸고(Sanders et al. 2012; Neale et al. 2012; O'Roak et al. 2012), 같은 달 Neuron에 한 편이 더 발표되었다(Iossifov et al. 2012). 네 연구 모두 자폐스펙트럼장애 환자와 그 가족의 엑솜을 시퀀싱하여 DNV를 체계적으로 발굴했다. 네 연구의 자료를 합치면 단백질 기능을 끊는 de novo loss-of-function(LoF) 변이가 우연으로 기대되는 것보다 약 두 배 많았다(He et al. 2013). 대조군을 잡는 방식은 연구마다 달랐다. 영향 없는 형제를 대조군으로 쓴 연구에서는 LoF DNV가 자폐 아동에서 형제보다 많았다(Sanders et al. 2012; Iossifov et al. 2012). 서열 맥락으로 계산한 기대 빈도를 대조로 쓴 연구에서는 전체 DNV 빈도가 기대보다 약간 높았지만 유의하지 않았다(Neale et al. 2012). 변이가 모인 유전자의 성격도 연구마다 달랐다. 가장 심한 DNV가 생긴 유전자의 39%는 β-catenin과 크로마틴 리모델링 단백질 네트워크로 이어졌고(O'Roak et al. 2012), LoF DNV가 생긴 유전자는 FMRP 연관 유전자와 많이 겹쳤으며 59개 가운데 13개는 전사 조절이나 크로마틴 리모델링에 관여했다(Iossifov et al. 2012). 반면 DNV가 기존의 시냅스 유전자 목록에 유의하게 많지 않았다는 보고도 있었다(Sanders et al. 2012). 네 연구 가운데 세 연구는 Simons Simplex Collection(SSC)에서 서로 겹치지 않는 가족을 분석했고 나머지 한 연구는 다섯 센터에서 모은 가족을 분석했다(Iossifov et al. 2012; Neale et al. 2012).

이 네 편의 논문은 DNV로 위험 유전자를 고르는 통계 방법의 출발점이기도 하다. 서로 관계없는 환자 여러 명에게서 같은 유전자에 DNV가 생길 확률을 유전자 크기와 GC 함량을 넣은 시뮬레이션으로 계산하면, nonsense나 splice site DNV가 한 유전자에 두 번 이상 생기는 일은 우연으로 보기 어려웠다(Sanders et al. 2012). 유전자마다 길이와 서열 맥락으로 DNV의 기대 수를 정하는 모델은 Neale et al. (2012)의 서열 맥락 모델을 Samocha et al. (2014)가 유전자별 확률로 확장한 것이다. TADA(transmission and de novo association)는 유전자별 변이율에 DNV, 부모에게서 전달된 변이, 환자-대조군 변이를 함께 넣어 유전자마다 FDR을 계산한다(He et al. 2013). 이 장에서 다루는 De Rubeis et al. (2014), Sanders et al. (2015), Satterstrom et al. (2020), Fu et al. (2022)는 모두 TADA나 그 개선판으로 위험 유전자를 찾았다. 개별 유전자 수준에서 통계적 유의성을 확보하려면 충분한 표본 크기가 필요했고 2012년의 표본 규모로는 [CHD8](https://www.genecards.org/cgi-bin/carddisp.pl?gene=CHD8), [SCN2A](https://www.genecards.org/cgi-bin/carddisp.pl?gene=SCN2A), [DYRK1A](https://www.genecards.org/cgi-bin/carddisp.pl?gene=DYRK1A), [KATNAL2](https://www.genecards.org/cgi-bin/carddisp.pl?gene=KATNAL2) 등 소수의 유전자만이 재현적으로 확인되었다. 그 가운데 CHD8은 ATP 의존 크로마틴 리모델링 인자를 만들고(O'Roak et al. 2012), SCN2A는 전압 의존 나트륨 채널의 α 소단위를 만든다(Sanders et al. 2012). 더 큰 코호트를 모으면 더 많은 유전자가 발견될 것이고 수렴의 패턴은 더 뚜렷해질 것이라는 예측이 가능했다. 그리고 그 예측은 2년 뒤 현실이 되었다.


# 시냅스, 전사 조절, 크로마틴의 세 경로

2012년의 토대 위에서, Autism Sequencing Consortium이 수행한 De Rubeis et al. (2014) 연구는 수렴을 본격적으로 보여주었다. 이 연구는 3,871명의 자폐스펙트럼장애 환자와 ancestry를 맞춘 대조군 또는 부모 대조군 9,937명을 대상으로 엑솜 시퀀싱을 수행했다. 엑솜(exome)이란 유전체 중 단백질로 번역되는 부분, 곧 엑손의 단백질 코딩 구간을 모은 것으로 사람 유전체의 약 1%인 30 Mb 정도다(Ng et al. 2009). 나머지 약 99%에는 조절 서열과 반복 서열, 아직 기능을 잘 모르는 서열이 들어 있다. 엑솜 시퀀싱은 이 1%만 골라 읽으므로 전체 유전체를 읽는 것보다 비용이 낮고 단백질을 바꾸는 변이를 효율적으로 찾아낸다. 앞 절의 2012년 연구들도 이 방법을 썼다. 당시 기준으로 가장 큰 자폐스펙트럼장애 엑솜 시퀀싱 연구에서, false discovery rate(FDR) 5% 기준으로 22개의 자폐스펙트럼장애 위험 유전자가 발견되었고 보다 넓은 FDR 30% 기준으로는 107개 유전자가 자폐스펙트럼장애 위험과 연관된 것으로 나타났다. 이 유전자들은 거의 모두 변이 불내성(constraint)이 높았다. 변이 불내성이 높은 유전자는 일반 인구에서 LoF 변이가 기대되는 수보다 훨씬 적게 발견되는 유전자다. 심각한 변이를 가진 사람이 자녀를 덜 남기면 그 변이가 집단에서 걸러지는 purifying selection(정화 선택)이 이 차이를 만든다(Lek et al. 2016). 22개 혹은 107개의 유전자를 기능적으로 분류하면 세 가지 주요 경로로 수렴했다. 첫째, 시냅스 형성과 기능에 관여하는 경로, 예를 들어 [SHANK3](https://www.genecards.org/cgi-bin/carddisp.pl?gene=SHANK3), [SYNGAP1](https://www.genecards.org/cgi-bin/carddisp.pl?gene=SYNGAP1), [NRXN1](https://www.genecards.org/cgi-bin/carddisp.pl?gene=NRXN1) 같은 유전자들이다. 둘째, 전사 조절(transcriptional regulation)에 관여하는 경로, [TBR1](https://www.genecards.org/cgi-bin/carddisp.pl?gene=TBR1), [ADNP](https://www.genecards.org/cgi-bin/carddisp.pl?gene=ADNP), [MYT1L](https://www.genecards.org/cgi-bin/carddisp.pl?gene=MYT1L) 같은 전사인자들이다. 셋째, 히스톤 변형 효소와 크로마틴 리모델러가 이루는 크로마틴 리모델링(chromatin remodeling) 경로이고 그 가운데 히스톤 리신 메틸화와 탈메틸화(histone lysine methylation/demethylation)를 맡는 효소가 가장 두드러졌다. CHD8, [ARID1B](https://www.genecards.org/cgi-bin/carddisp.pl?gene=ARID1B), [KDM5B](https://www.genecards.org/cgi-bin/carddisp.pl?gene=KDM5B), [SETD5](https://www.genecards.org/cgi-bin/carddisp.pl?gene=SETD5) 같은 유전자들이 이 경로에 든다. 시냅스 경로에는 전압 의존성 이온 채널(voltage-gated ion channel) 유전자들도 들어 있었다. 수백 개까지 확장될 수 있는 위험 유전자 목록이 결국 서너 개의 생물학적 주제로 축약된다.


# 더 큰 코호트, 더 뚜렷한 수렴

De Rubeis et al. (2014) 이후 유전체 연구의 규모는 더욱 확대되었다. Satterstrom et al. (2020) 연구는 35,584명의 총 표본에서 11,986명의 자폐스펙트럼장애 환자를 포함하는, 당시까지 가장 큰 규모의 자폐스펙트럼장애 엑솜 시퀀싱 연구였다. Autism Sequencing Consortium과 iPSYCH-Broad Consortium이 공동으로 수행한 이 연구는 FDR 10% 기준으로 102개의 자폐스펙트럼장애 위험 유전자를 발견했다. 환자 수는 De Rubeis et al. (2014)의 3,871명에서 약 3배로 늘었고 같은 FDR 10% 기준의 유전자는 33개에서 102개로 늘었다(Sanders et al. 2015; Satterstrom et al. 2020). 102개 유전자 가운데 58개는 유전자 발현 조절(gene expression regulation, GER), 24개는 신경 소통(neuronal communication, NC)으로 분류되었고 나머지는 세포골격 조직화에 관여하는 9개와 기타 11개였다(Satterstrom et al. 2020). 유전자 발현 조절은 크로마틴 조절 인자와 전사인자처럼 다른 유전자가 언제 얼마나 발현되는지를 조절하는 유전자들의 범주다. 신경 소통은 시냅스 기능처럼 뉴런들이 서로 신호를 주고받는 과정에 관여하는 유전자들이다. GER 유전자는 태아기 초기부터 후기까지 발현이 가장 높았고 NC 유전자는 태아 중기 후반에서 영아기 사이에 발현이 가장 높았다. 논문은 두 범주의 변이가 각각 신경 발달의 변화와 신경 생리의 변화를 일으킨다고 해석했다. 발현 시기와 세포 유형을 함께 본 결과는 20장에서 다룬다.

Satterstrom et al. (2020) 연구에서 또 하나의 중요한 관찰은 102개 유전자들이 크게 두 가지 표현형 집단과 연관된다는 점이었다. 심한 신경발달 지연(neurodevelopmental delay, NDD)으로 모집된 5,264개 trio와 자폐로 모집된 trio에서 기능을 손상하는(disruptive) DNV의 상대 빈도를 비교하자, 49개 유전자는 NDD 쪽에서 더 자주, 53개 유전자는 자폐 쪽에서 더 자주 나타났다(53개 가운데 3개는 환자-대조군 자료로 배정). 49개와 53개로 나뉜 결과는 자폐스펙트럼장애에 표현형의 심각도와 특성에 따라 부분적으로 다른 위험 유전자 집합이 관여함을 가리킨다. 자폐로 모집된 환자 안에서도 NDD 쪽 유전자에 disruptive DNV가 있는 환자는 다른 환자보다 IQ가 낮았다. 이 발견은 Fu et al. (2022) 연구에서 더 정교하게 확장되었다. 이 연구는 자폐 코호트 63,237명(자폐 환자 20,627명)이라는 당시 최대 규모 자료에서 FDR ≤ 0.001 기준 72개, FDR ≤ 0.05 기준 185개의 자폐스펙트럼장애 위험 유전자를 발견했다. 이 연구는 발달 지연(developmental delay, DD) 코호트 91,605명을 함께 분석해 자폐 코호트에서 변이가 더 잦은 ASD-predominant 유전자 36개와 DD 코호트에서 더 잦은 DD-predominant 유전자 82개를 골랐다. 수정 후 6~27주(PCW) 태아 피질 세포 37,000여 개의 단일 세포 자료에서 DD-predominant 유전자는 progenitor와 미성숙 뉴런처럼 덜 분화한 세포에서, ASD-predominant 유전자는 성숙 중인 excitatory neuron(maturing excitatory neuron)에서 발현이 높았다. 논문은 이 결과를 발달의 이른 시기에 넓게 생긴 장애는 심한 DD를, 늦은 시기에 뉴런에 한정된 장애는 사회적 상호작용처럼 자폐의 특징이 되는 영역의 장애를 낳는다는 기대와 맞는다고 해석했다. 이 해석은 유전자군의 발현 양상과의 상관에 근거한다. 발현 시기와 세포 유형의 교차는 20장에서 자세히 다룬다. Sanders et al. (2015)이 Neuron에 발표한 연구는 다른 각도에서 같은 결론을 확인해줬다. 이 연구는 작은 de novo deletion을 TADA에 더해 엑솜의 de novo single nucleotide variant(SNV) 자료와 통합 분석하여, 6개 CNV 구간과 65개 유전자로 이루어진 71개의 자폐스펙트럼장애 위험 locus를 찾았다(FDR ≤ 0.1). 이 유전자들의 기능 분석(enrichment analysis)은 크로마틴 조절과 시냅스 기능이라는 두 경로로의 수렴을 다시 한 번 확인했다. ARID1B, CHD8, KDM5B 같은 크로마틴 조절 유전자들과 [SHANK2](https://www.genecards.org/cgi-bin/carddisp.pl?gene=SHANK2), SYNGAP1, NRXN1 같은 시냅스 기능 유전자들이 두 주요 군을 이루고 있었다. 이 연구는 또 유전자가 7개 이하인 작은 de novo deletion 안에는 보통 단 하나의 고효과 위험 유전자가 들어 있는 반면, 그보다 큰 de novo CNV 안에는 효과가 중간인 위험 유전자가 여러 개 들어 있을 가능성이 크다는 구조적 통찰도 제공했다.


# 조현병 de novo variant의 시냅스 네트워크 수렴

조현병의 기능적 수렴을 확인한 중요한 연구가 Fromer et al. (2014)이 Nature에 발표한 논문이다. 이 연구는 623개 조현병(schizophrenia) 가계(trio)의 엑솜 시퀀싱으로 DNV를 분석했다. 조현병은 자폐스펙트럼장애와는 다른 임상적 특성을 가지며 발병 연령도 다르고 진단 기준도 다르다. 그런데 DNV가 어떤 유전자들에 많은지를 분석하자, 자폐스펙트럼장애에서 발견된 것과 매우 유사한 패턴이 나타났다. 조현병의 DNV는 [ARC](https://www.genecards.org/cgi-bin/carddisp.pl?gene=ARC) 복합체(ARC complex) 유전자들과 NMDA 수용체 복합체(NMDAR complex) 유전자들에 유의하게 많았다. ARC 복합체는 ARC(activity-regulated cytoskeleton-associated protein)와 상호작용하는 단백질의 묶음이고 NMDAR 복합체와 함께 glutamatergic 시냅스에서 시냅스 강도를 조절하는 데 핵심 역할을 한다. 시냅스 가소성(plasticity)이란 경험에 따라 두 뉴런 사이의 연결 강도가 변하는 능력이다. ARC는 기억과 연결된 시냅스 강도 변화를 굳히는 일과 발달 중 시냅스 제거를 조절하는 일을 포함해 알려진 거의 모든 형태의 시냅스 가소성에 관여한다.

FMRP 표적 유전자(FMRP target genes)에도 DNV가 유의하게 많았다. FMRP는 취약 X 증후군(Fragile X syndrome)을 유발하는 [FMR1](https://www.genecards.org/cgi-bin/carddisp.pl?gene=FMR1) 유전자가 만드는 단백질인데, 수백 개의 다른 유전자들의 mRNA에 결합하여 그것들의 번역(translation)을 조절한다(Darnell et al. 2011). FMRP는 일종의 번역 브레이크 역할을 하는데 "지금은 이 단백질 너무 많이 만들지 마"라는 지시를 내리는 분자다. FMRP가 없으면 이 브레이크가 사라져 일부 시냅스 단백질이 과잉으로 만들어진다. FMRP가 없는 마우스에서는 dendritic spine이 늘고 시냅스 가지치기가 잘 일어나지 않는다는 보고가 많지만 나이와 뇌 영역에 따라 반대 결과나 차이가 없다는 결과도 있다(Faust et al. 2021). FMRP가 결합하는 mRNA들의 목록은 시냅스 기능과 관련된 유전자들로 풍부하게 채워져 있다. 이 연구에서 조현병의 DNV가 FMRP 표적 유전자들에 많다는 결과는 조현병에서도 시냅스 가소성 기전이 교란된다는 또 하나의 증거다. 더 나아가, 이 연구는 조현병의 LoF DNV가 자폐스펙트럼장애에서 LoF DNV가 생긴 유전자들에 유의하게 많다는 것도 보였다(p=0.0007). 임상 진단이 다른 두 질환이 DNV가 생기는 유전자의 일부를 공유한다. 자폐스펙트럼장애와 조현병에서 함께 시냅스 기능 유전자에 변이가 많다는 결과는 glutamatergic 시냅스의 가소성 조절을 두 질환이 공유하는 발병 기전의 후보로 가리킨다. 물론 두 질환은 다르다. 자폐스펙트럼장애에서는 크로마틴 리모델링 경로가 두드러졌고(De Rubeis et al. 2014) 조현병에서는 ARC 복합체와 NMDAR 복합체가 두드러졌다(Fromer et al. 2014). 하지만 시냅스 네트워크라는 공통된 수렴 지점은 두 질환이 일부 공통된 분자적 취약성을 공유하는 연속체 위에 있을 수 있음을 가리킨다. 이 결과는 여러 질환의 결과를 함께 분석하는 연구가 각 질환의 이해를 넓힐 수 있다는, 아직 논란이 있는 주장을 지지한다(Fromer et al. 2014).


# CNV 연구에서 본 수렴

CNV 수준의 수렴은 자폐스펙트럼장애 환자 2,446명의 가족과 대조군 2,640명을 분석한 Pinto et al. (2014) 연구에서 볼 수 있다. CNV란 유전체의 특정 구간이 정상보다 더 많이 혹은 더 적게 복제되어 있는 현상으로, 보통 1 kb 이상의 크기로 정의한다(Redon et al. 2006). SNV가 책에서 철자 하나가 잘못 쓰인 것이라면 CNV는 책의 한 단락 전체가 사라지거나 두 번 중복 인쇄된 것에 해당한다. SNV와 달리, CNV는 동시에 여러 유전자에 영향을 미칠 수 있고 따라서 그 영향이 더 복잡하고 광범위할 수 있다. 유럽계 환자 2,147명과 대조군을 비교하자 환자는 대조군보다 희귀 CNV가 영향을 주는 유전자 수가 1.41배 많았고 이 차이는 deletion과 duplication에서 모두 나타났다. 이 변이들이 영향을 미치는 유전자들의 기능적 범주를 분석하면 역시 시냅스 기능, 신경 발달, 크로마틴 리모델링 경로로 수렴했다. 특히 de novo CNV가 건드린 유전자의 네트워크 분석에서 크로마틴과 전사 조절 유전자가 유의하게 많았고(FDR < 10%), 대조군의 de novo CNV로 같은 분석을 하면 유의한 결과가 나오지 않았다. Pinto et al. (2014)은 De Rubeis et al. (2014)의 엑솜 결과보다 반년 먼저 발표되었고 두 연구는 서로 다른 종류의 유전 변이에서 같은 크로마틴 리모델링 경로를 가리켰다. SNV든 CNV든, 크고 작은 유전 변이들이 같은 세포 경로에 모인다. 더욱이 CNV가 영향을 미치는 유전자들과 de novo SNV가 영향을 미치는 유전자들이 단백질 상호작용 네트워크(protein-protein interaction network) 수준에서 서로 연결되어 있다는 것도 보였다. 다른 종류의 유전 변이들이 같은 단백질 상호작용 망 안의 서로 다른 노드들을 건드리고 있는 셈이다.


# 기능적 수렴과 공통 경로 치료

자폐스펙트럼장애와 관련 신경발달 질환의 위험 유전자 수백 개가 서너 가지 공통 경로로 수렴한다면 그 공통 경로를 표적하는 치료법은 서로 다른 유전적 원인을 가진 환자들에게 광범위하게 적용될 수 있다. 예를 들어 시냅스 경로 수렴의 발견은 흥분/억제 균형(E/I balance)을 회복하는 것이 다양한 유전적 원인을 가진 자폐스펙트럼장애 환자들에게 공통적으로 도움이 될 수 있다는 가설로 이어진다. 서로 다른 시냅스 유전자들이 손상되더라도 결과적으로 흥분성과 억제성 신경 전달의 불균형이 생긴다면 그 불균형을 보정하는 방식의 개입이 효과를 가질 수 있다. 크로마틴 리모델링 경로의 수렴은 특정 크로마틴 수정 효소들의 활성을 조절하는 약물이 CHD8, ARID1B, KDM5B 등 여러 다른 크로마틴 유전자들에 변이가 있는 환자들에게 공통적으로 적용될 수 있는 가능성을 열어준다. 물론 이 경로들은 뇌에서만 작동하는 것이 아니기 때문에 특이성을 확보하는 것이 쉽지 않지만 경로 수렴의 발견은 적어도 어디를 봐야 하는지를 알려준다. 우리는 더 많은 위험 유전자를 발견할수록, 역설적으로 그 다양성 안에서 공통된 생물학적 주제를 더 뚜렷하게 볼 수 있게 된다. 서로 다른 위험 유전자들을 기능적 경로별로 묶어 보면, 수백 개의 다양성이 몇 가지 공통 주제로 수렴하는 질서가 드러난다. 이 공통 경로가 치료 전략의 표적 후보다.

Fazel Darbandi et al. (2024)의 연구는 자폐 연관 transcriptional regulator(TR, 다른 유전자의 발현을 조절하는 단백질) 다섯 개, 즉 ARID1B, [BCL11A](https://www.genecards.org/cgi-bin/carddisp.pl?gene=BCL11A), [FOXP1](https://www.genecards.org/cgi-bin/carddisp.pl?gene=FOXP1), TBR1, TCF7L2가 사람 태아 피질(임신 23주, GW23)과 마우스 배아 피질에서 어떤 유전체 위치에 결합하는지를 ChIP-seq(chromatin immunoprecipitation sequencing)으로 직접 측정했다. 이 연구가 TR이라고 부르는 범주는 다른 유전자의 발현에 영향을 주는 단백질을 모두 묶은 것으로, TBR1, FOXP1 같은 전사인자와 히스톤 변형 효소, CHD8 같은 크로마틴 리모델러를 함께 포함한다. ARID1B는 앞 절에서 크로마틴 리모델링 유전자로 분류했고 이 연구에서도 BCL11A와 함께 BAF 크로마틴 리모델링 복합체의 DNA 결합 소단위로 소개되며 TR 다섯 개에 든다. 다섯 TR이 모두 함께 결합하는 유전체 위치는 프로모터 근위 영역(전사 시작점 위쪽 2,000 bp 이내)에서만 12,347개에 달했다. 그리고 Satterstrom et al. (2020)이 발견한 102개 자폐스펙트럼장애 위험 유전자들 중 96개가 이 공유 결합 특징(shared co-binding signature)을 보유하고 있었다. 다만 자폐 유전자가 아닌 단백질 코딩 유전자에서도 65.7%가 같은 결합 양상을 보여 이 특징만으로 자폐 유전자를 가려낼 수는 없다. 더 나아가 마우스 피질 배양 세포에서 CRISPRi로 Arid1b와 Tbr1의 발현을 각각 낮추자 두 실험에서 수렴하는 전사체 변화가 나타났고 그 변화의 패턴은 자폐스펙트럼장애 환자의 사후 뇌에서 보고된 전사체 특징과 상관을 보였다. 여러 위험 유전자가 같은 TR 묶음의 결합을 공유한다는 이 결과를 조절 수렴(regulatory convergence)이라고 부를 수 있다. 수백 개의 자폐스펙트럼장애 위험 유전자들이 같은 경로에 속해 있다는 것이 경로 수렴이라면 그 유전자들이 태아 피질 발달 중에 소수의 TR에 함께 조절될 수 있다는 것은 그보다 상위의 수렴이다. 다만 이 모델은 SCN2A, SYNGAP1처럼 TR이 아닌 자폐 유전자의 변이가 어떻게 비슷한 결과를 낳는지는 아직 설명하지 못하고 마우스 배양 세포에서 발현을 75~95% 낮춘 실험이 사람 뇌에서 유전자 한 사본이 처음부터 없는 상태(발현 50%)를 얼마나 반영하는지도 확인해야 한다.

---

References

Sanders, S. J., Murtha, M. T., Gupta, A. R., Murdoch, J. D., Raubeson, M. J., Willsey, A. J., ... & State, M. W. (2012). De novo mutations revealed by whole-exome sequencing are strongly associated with autism. *Nature*, 485(7397), 237–241. doi:10.1038/nature10945

Neale, B. M., Kou, Y., Liu, L., Ma'ayan, A., Samocha, K. E., Sabo, A., ... & Daly, M. J. (2012). Patterns and rates of exonic de novo mutations in autism spectrum disorders. *Nature*, 485(7397), 242–245. doi:10.1038/nature11011

Ng, S. B., Turner, E. H., Robertson, P. D., Flygare, S. D., Bigham, A. W., Lee, C., ... & Shendure, J. (2009). Targeted capture and massively parallel sequencing of 12 human exomes. *Nature*, 461(7261), 272–276. doi:10.1038/nature08250

O'Roak, B. J., Vives, L., Girirajan, S., Karakoc, E., Krumm, N., Coe, B. P., ... & Eichler, E. E. (2012). Sporadic autism exomes reveal a highly interconnected protein network of de novo mutations. *Nature*, 485(7397), 246–250. doi:10.1038/nature10989

Iossifov, I., Ronemus, M., Levy, D., Wang, Z., Hakker, I., Rosenbaum, J., ... & Wigler, M. (2012). De novo gene disruptions in children on the autistic spectrum. *Neuron*, 74(2), 285–299. doi:10.1016/j.neuron.2012.04.009

Betancur, C. (2011). Etiological heterogeneity in autism spectrum disorders: More than 100 genetic and genomic disorders and still counting. *Brain Research*, 1380, 42–77. doi:10.1016/j.brainres.2010.11.078

He, X., Sanders, S. J., Liu, L., De Rubeis, S., Lim, E. T., Sutcliffe, J. S., ... & Roeder, K. (2013). Integrated model of de novo and inherited genetic variants yields greater power to identify risk genes. *PLoS Genetics*, 9(8), e1003671. doi:10.1371/journal.pgen.1003671

Samocha, K. E., Robinson, E. B., Sanders, S. J., Stevens, C., Sabo, A., McGrath, L. M., ... & Daly, M. J. (2014). A framework for the interpretation of de novo mutation in human disease. *Nature Genetics*, 46(9), 944–950. doi:10.1038/ng.3050

De Rubeis, S., He, X., Goldberg, A. P., Poultney, C. S., Samocha, K., Cicek, A. E., ... & Buxbaum, J. D. (2014). Synaptic, transcriptional and chromatin genes disrupted in autism. *Nature*, 515(7526), 209–215. doi:10.1038/nature13772

Lek, M., Karczewski, K. J., Minikel, E. V., Samocha, K. E., Banks, E., Fennell, T., ... & MacArthur, D. G. (2016). Analysis of protein-coding genetic variation in 60,706 humans. *Nature*, 536(7616), 285–291. doi:10.1038/nature19057

Satterstrom, F. K., Kosmicki, J. A., Wang, J., Breen, M. S., De Rubeis, S., An, J. Y., ... & Buxbaum, J. D. (2020). Large-scale exome sequencing study implicates both developmental and functional changes in the neurobiology of autism. *Cell*, 180(3), 568–584.e23. doi:10.1016/j.cell.2019.12.036

Sanders, S. J., He, X., Willsey, A. J., Ercan-Sencicek, A. G., Samocha, K. E., Cicek, A. E., ... & State, M. W. (2015). Insights into autism spectrum disorder genomic architecture and biology from 71 risk loci. *Neuron*, 87(6), 1215–1233. doi:10.1016/j.neuron.2015.09.016

Fromer, M., Pocklington, A. J., Kavanagh, D. H., Williams, H. J., Dwyer, S., Gormley, P., ... & O'Donovan, M. C. (2014). De novo mutations in schizophrenia implicate synaptic networks. *Nature*, 506(7487), 179–184. doi:10.1038/nature12929

Darnell, J. C., Van Driesche, S. J., Zhang, C., Hung, K. Y. S., Mele, A., Fraser, C. E., ... & Darnell, R. B. (2011). FMRP stalls ribosomal translocation on mRNAs linked to synaptic function and autism. *Cell*, 146(2), 247–261. doi:10.1016/j.cell.2011.06.013

Faust, T. E., Gunner, G., & Schafer, D. P. (2021). Mechanisms governing activity-dependent synaptic pruning in the developing mammalian CNS. *Nature Reviews Neuroscience*, 22(11), 657–673. doi:10.1038/s41583-021-00507-y

Redon, R., Ishikawa, S., Fitch, K. R., Feuk, L., Perry, G. H., Andrews, T. D., ... & Hurles, M. E. (2006). Global variation in copy number in the human genome. *Nature*, 444(7118), 444–454. doi:10.1038/nature05329

Pinto, D., Delaby, E., Merico, D., Barbosa, M., Merikangas, A., Klei, L., ... & Scherer, S. W. (2014). Convergence of genes and cellular pathways dysregulated in autism spectrum disorders. *American Journal of Human Genetics*, 94(5), 677–694. doi:10.1016/j.ajhg.2014.03.018

Fu, J. M., Satterstrom, F. K., Peng, M., Brand, H., Collins, R. L., Dong, S., ... & Talkowski, M. E. (2022). Rare coding variation provides insight into the genetic architecture and phenotypic context of autism. *Nature Genetics*, 54(9), 1320–1331. doi:10.1038/s41588-022-01104-0

Fazel Darbandi, S., An, J. Y., Lim, K., Page, N. F., Liang, L., Young, D. M., Ypsilanti, A. R., State, M. W., Nord, A. S., Sanders, S. J., & Rubenstein, J. L. R. (2024). Five autism-associated transcriptional regulators target shared loci proximal to brain-expressed genes. *Cell Reports*, 43(6), 114329. doi:10.1016/j.celrep.2024.114329


---

> **주요 용어 안내**
>
> **엑솜 시퀀싱(exome sequencing)**: 유전체에서 단백질을 코딩하는 엑손 부분만 선택적으로 시퀀싱하는 방법. 전체 유전체의 약 1%만 읽으면서 단백질을 바꾸는 변이를 효율적으로 찾는다.
>
> **CNV(copy number variant)**: 유전체의 일부가 빠지거나(deletion) 늘어나(duplication) 그 구간의 사본 수가 변하는 유전변이. SNV보다 크기가 크며 여러 유전자에 동시에 영향을 미칠 수 있다.
>
> **FMRP 표적 유전자**: 취약 X 증후군을 일으키는 FMR1 유전자가 만드는 단백질(FMRP)이 조절하는 유전자들의 목록. 시냅스 기능 유전자가 많이 포함되어 있으며 자폐스펙트럼장애와 조현병의 위험 유전자들이 이 목록에 많다.
>
> **조절 수렴(regulatory convergence)**: 서로 다른 위험 유전자들이 같은 TR 묶음의 결합을 공유한다는 관찰. 경로 수준의 수렴보다 한 단계 위에서 여러 위험 유전자가 함께 조절될 수 있는 기전을 제시한다.
