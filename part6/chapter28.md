# Chapter 28. 오가노이드의 미래

뇌 오가노이드(organoid) 연구에는 세 가지 기술이 함께 쓰인다. 단일 세포 유전체학이 세포 유형의 정밀한 분류를 가능하게 했고, CRISPR 유전자 편집이 특정 유전자의 기능을 정확하게 교란할 수 있게 했으며, 인공지능(AI)이 복잡한 다차원 데이터에서 패턴을 찾아내기 시작했다. 세 기술을 오가노이드에 함께 쓰면 유전자를 하나씩 결손시키면서 그 유전자가 뇌 발달의 어떤 단계에 어떤 영향을 미치는지를 단일 세포 수준에서 추적할 수 있다. 수십 개의 유전자를 동시에 교란하고 그 결과를 체계적으로 비교할 수도 있고, 그 결과로 나온 방대한 데이터를 AI로 해석하여 인간 뇌 발달의 유전자 회로를 추정할 수도 있다. 이런 실험의 바탕은 isogenic 대조군(isogenic control)이다. 두 세포주가 오직 관심 있는 유전자 변이만 다르고 나머지 유전체는 동일하다면, 그 변이가 세포에 미치는 효과를 다른 유전적 배경의 혼란 없이 깨끗하게 볼 수 있다. 환자의 유도만능줄기세포(induced pluripotent stem cell, iPSC)에서 문제가 되는 변이를 CRISPR로 교정한 세포주와 교정하지 않은 원래 세포주를 나란히 오가노이드로 만들면, 그 변이가 신경 발달에 미치는 효과를 직접 비교할 수 있다. 척수성 근위축증(spinal muscular atrophy) 환자의 iPSC에서 *SMN2*의 염기 하나를 교정하고 원래 세포주와 나란히 척수 오가노이드로 키운 연구가 그 예다(Grass et al. 2024). 반대로 정상 세포주에 특정 변이를 CRISPR로 도입하고 편집 과정만 거친 원래 세포주와 비교할 수도 있다(Fleck et al. 2023; Kim et al. 2025). 이 전략을 쓰면 특정 유전자의 기능을 발달의 맥락에서 살펴볼 수 있다.


# 오가노이드와 CRISPR를 이용한 유전자 기능 해부

오가노이드에서 CRISPR 편집(CRISPR editing)을 사용하는 방식은 두 가지다. 첫째는 단일 유전자를 대상으로 하는 집중적 접근이다. 특정 유전자가 신경 발달에 어떤 역할을 하는지, 어떤 발달 단계에서 어떤 세포 유형에 영향을 미치는지를 집중적으로 파고드는 방식이다. *GLI3* knockout iPSC 세포주와 편집 과정만 거친 대조 세포주로 오가노이드를 만들어 비교한 실험이 이 방식의 예다. GLI3가 없는 오가노이드에서는 피질 운명이 줄었고, 이어서 GLI3가 조절하는 두 가지 regulome을 구분하는 분석이 가능했다(Fleck et al. 2023). 둘째는 수십 개에서 수백 개의 유전자를 동시에 교란하는 pooled CRISPR 스크린(pooled CRISPR screen) 방식이다. 각 세포에 서로 다른 guide RNA(gRNA)를 도입하고, 그 후 단일 세포 시퀀싱으로 어떤 유전자가 결손된 세포가 어떤 발달 운명을 택했는지를 역추적한다(원리는 30장, 오가노이드 스크린은 31장). GLI3도 처음에는 20개 전사인자를 함께 교란한 pooled 스크린에서 피질 운명에 필요한 유전자로 나타났고, knockout 오가노이드는 그 결과를 다시 확인한 것이다(27장). 이 방식은 한 번의 실험에서 수십 개 유전자의 기능을 동시에 스크리닝할 수 있어 효율적이다. 이런 접근은 유전자가 어떤 메커니즘을 통해 뇌 발달에 관여하는지를 밝힌다. 발달 중의 오가노이드는 수십 가지 세포 상태가 공존하는 동적인 시스템이다. 어떤 유전자를 교란했을 때 특정 세포 유형의 비율이 변하는지, 특정 발달 단계에서만 효과가 나타나는지, 아니면 성숙한 뉴런의 전기생리학적 특성에 영향을 미치는지를 단일 세포 해상도로 추적할 수 있다. 단일 세포 해상도란 수만 개의 세포 각각을 개별적으로 분석하여, 어떤 세포가 어떻게 변했는지 세세하게 볼 수 있다는 뜻이다. 마우스 결손 실험은 살아 있는 뇌 전체에서 효과를 보게 하고, 오가노이드 실험은 인간 세포에서 세포 유형 수준의 해상도로 유전자 기능을 보게 한다.


# 신생 마우스 뇌에 이식한 인간 세포의 키메라 뇌

오가노이드 기술의 또 다른 발전 방향은 생체 내 환경과의 결합이다. 오가노이드의 가장 큰 한계 중 하나는 혈관, 면역 세포, 그리고 실제 뇌의 기계적 환경이 없다는 것이다. 이 한계를 우회하는 방법이 키메라 뇌 모델(chimeric brain model)이다. 여기서 키메라 뇌는 인간 세포가 마우스 뇌 안에 들어가 마우스 세포와 섞여 사는 뇌를 말한다. 인간 줄기세포에서 만든 흩어진 신경 세포나 오가노이드 전체를 마우스 뇌에 이식하면, 인간 세포가 마우스 뇌의 생리적 환경, 즉 혈관, 면역 시스템, 기계적 신호 속에서 발달하고 배양 접시에서보다 기능과 다양성이 나아진다(Jin et al. 2025). Rutgers 대학교 Peng Jiang 연구실의 연구(Jin et al. 2025)는 신경 전구세포와 microglia 전구세포를 함께 이식해 이 접근을 한 단계 더 발전시켰다. 이 연구는 인간 iPSC와 인간 배아줄기세포(hESC)에서 두 가지 전구세포를 각각 만들었다. 첫째는 primitive neural progenitor cell(pNPC)로, 뉴런과 astrocyte(성상세포), oligodendrocyte(희소돌기세포) 계통 세포의 전구체 역할을 한다. 전구세포란 아직 최종 정체성을 갖지 않은 미성숙한 세포로, 이후 특정 조건에 따라 여러 종류의 세포로 분화할 수 있다. 둘째는 primitive macrophage progenitor(PMP)로, 뇌의 면역 세포인 microglia(미세아교세포)의 전구체다. 두 전구세포는 1:1 비율로 섞여 생후 0일(P0) 면역 결핍 마우스의 해마와 뇌량(corpus callosum)에 함께 이식되었다. 면역 결핍 마우스란 정상적인 면역 반응이 없는 마우스로, 이런 마우스에 이식하면 마우스의 면역계가 인간 세포를 공격하지 않아 인간 세포가 살아남을 수 있다.

결과는 마우스 계통에 따라 달랐다. 인간 *CSF1* 유전자를 넣은 면역 결핍 마우스(Rag2−/− IL2rγ−/− hCSF1KI, 논문의 hMAN 마우스)에서는 이식 7개월 뒤 인간 세포 가운데 55.5%가 NeuN+ 뉴런, 19.3%가 GFAP+ astrocyte, 6.0%가 IBA1+ microglia였다. 18.8%는 OLIG2+였는데, OLIG2는 glia 전구세포와 oligodendrocyte 계통을 함께 표시하는 마커다. 수초가 정상인 이 뇌에서 pNPC는 glia 가운데 주로 astrocyte 계통으로 분화했다. 수초 단백질 MBP를 만들지 못하는 shiverer 마우스(shi/shi × Rag2−/−, 논문의 hMON 마우스)에 같은 방식으로 이식하자, 이식 3개월 뒤 NG2+ 인간 oligodendrocyte precursor cell(OPC)이 많이 생겼고 MBP+ 성숙 oligodendrocyte도 일부 나타났다. 그래서 인간 뉴런, astrocyte, oligodendrocyte 계통 세포, microglia가 한 마우스 뇌 안에서 함께 자라는 모델이 만들어졌지만, 성숙 oligodendrocyte는 수초가 제대로 만들어지지 않는 shiverer 마우스에서 확인되었다. 이식 3개월 뒤 hMAN 마우스의 인간 세포 23,994개를 단일 세포 RNA 시퀀싱으로 분석하자, 인간 astrocyte는 실제 발달 중인 인간 뇌에서 볼 수 있는 것처럼 초기 전구 상태에서 성숙한 상태까지 다섯 단계로 나뉘었다. 리간드와 수용체의 발현으로 세포 사이의 신호를 추정한 분석에서는 뉴런과 astrocyte 사이의 NRXN-NLGN3 신호, microglia와 astrocyte 사이의 SPP1과 PTN-MK 신호가 두드러졌다(자세한 결과는 12장).


이 키메라 뇌에서는 인간 microglia와 인간 뉴런이 함께 자라므로 두 세포 사이의 상호작용을 볼 수 있다. Microglia는 뇌의 대식세포로, 시냅스 가지치기(synaptic pruning), 신경 염증(neuroinflammation), 세포 잔해 제거 등 다양한 기능을 한다. 시냅스 가지치기는 발달 중에 필요 이상으로 만들어진 시냅스를 없애는 과정이다(13장). 오가노이드 안에서 생긴 인간 microglia의 돌기 안에서 시냅스 단백질이 관찰된 적이 있고(Ormel et al. 2018), 같은 연구실은 앞서 인간 microglia만 이식한 키메라 뇌에서 microglia가 시냅스 단백질을 삼킨 모습을 초해상도 영상으로 보였다(Xu et al. 2020). 이번 키메라 뇌에는 인간 microglia와 인간 뉴런이 한 생체 뇌에 함께 있었다. 7개월 된 hMAN 마우스의 고정 뇌 절편을 초해상도 현미경(super-resolution microscopy)과 3차원 재구성으로 보았다. 인간 특이 시냅스 단백질 synaptophysin의 점들이 인간 microglia 안에 들어 있었다. 저자들은 이 점들을 인간 microglia가 인간 시냅스 단백질을 삼킨 흔적으로 해석했다.


# 오가노이드 기술의 현재 한계와 극복 방향

가장 근본적인 문제는 혈관화(vascularization)의 부재다. 실제 뇌에서는 촘촘한 혈관망이 산소와 영양분을 공급한다(15장). 오가노이드에는 혈관이 없다. 산소와 영양분은 확산으로만 전달되므로, 오가노이드가 특정 크기 이상으로 자라면 내부 세포들이 죽기 시작한다(Mansour et al. 2018; Qian et al. 2020). 도시가 아무리 커져도 상하수도 시스템이 없으면 중심부부터 망가지는 것과 같다. 혈관이 없는 피질 오가노이드도 지름 3.5~4 mm까지 자라지만, 배양 70일에는 세포의 약 35%가 죽어 가는 세포의 표지(TUNEL)를 보였다(Cakir et al. 2019). 혈관 세포를 오가노이드에 통합하려는 시도는 여러 연구실에서 이루어지고 있다. 인간 endothelial cell(내피세포)을 오가노이드와 공배양해 관 모양의 구조를 만들거나, 줄기세포의 일부가 내피 분화를 이끄는 전사인자 ETV2를 발현하게 만들어 오가노이드 내부에 혈관 유사 구조를 만드는 방법이 있다(Cakir et al. 2019). ETV2로 혈관 유사 구조를 만든 오가노이드는 배양 120일에도 세포 죽음이 적었고 기능적으로 더 성숙했다(Cakir et al. 2019). 앞 절의 이식도 혈관 문제를 푸는 길이다. 성체 마우스 뇌에 이식한 오가노이드에는 이식 뒤 2주 안에 숙주의 혈관이 들어왔고, 혈관이 들어오지 않은 이식편은 살아남지 못했다(Mansour et al. 2018).


두 번째 장애물은 면역 세포의 부재다. 뇌의 대식세포인 microglia는 발달 중의 시냅스 가지치기, 뉴런의 생존과 사멸 조절, 신경회로의 정밀화에 능동적으로 참여한다(Ormel et al. 2018). Microglia는 뉴런이나 astrocyte와 발생 기원이 달라서, 신경외배엽으로 분화를 몰아가는 유도 프로토콜의 오가노이드에는 대개 없다. 뉴런과 astrocyte는 신경외배엽에서 유래하지만, microglia는 난황낭(yolk sac)의 전구세포에서 생겨 임신 4.5~5.5주(GW) 무렵 뇌로 들어온다(Schafer et al. 2023). 다만 억제제를 쓰지 않는 비유도(unguided) 오가노이드에서는 함께 생긴 중배엽 전구세포가 microglia로 저절로 분화하기도 한다(Ormel et al. 2018). Microglia를 오가노이드에 통합하는 방법은 크게 두 가지로 탐색된다. 하나는 별도로 분화시킨 microglia 유사 세포를 오가노이드와 융합하는 것이고(Popova et al. 2021; Park et al. 2023), 다른 하나는 microglia의 전구세포를 처음부터 오가노이드 분화 프로토콜에 포함하는 것이다(Jin et al. 2025). 오가노이드에 넣은 microglia는 신경 전구세포의 증식을 줄이고 축삭 형성을 늘렸으며(Park et al. 2023), radial glia의 DNA 손상과 세포 스트레스를 줄였다(Popova et al. 2021).

세 번째 장애물은 성숙도(maturation)다. 오가노이드는 수개월 동안 태아기에 해당하는 상태에 머물고, 피질 오가노이드를 250~300일 넘게 키워야 출생 전후의 전사 상태로 넘어간다(Gordon et al. 2021). 인간 뇌의 발달은 출생 뒤에도 이어지고, 시냅스 가지치기와 수초화(myelination)도 출생 뒤에 계속된다. 수초화는 oligodendrocyte가 뉴런의 축삭을 감싸 전기 신호가 훨씬 빠르게 전달되도록 하는 과정이다(14장). 오가노이드를 더 오래, 더 효과적으로 성숙시키는 방법에 대한 연구가 활발하다. 오가노이드를 얇게 잘라 공기와 배양액의 경계에서 키우는 기액 계면(air-liquid interface, ALI) 배양은 산소 공급을 늘려 뉴런의 생존과 축삭 성장을 개선했다(Giandomenico et al. 2019). 잘라서 키운 피질 오가노이드는 임신 후기의 피질처럼 위층과 아래층의 뉴런이 나뉜 피질판을 만들었다(Qian et al. 2020). 오가노이드에는 생체 뇌의 연결이 없어 성숙이 제한되는데, 신생 쥐의 체감각 피질에 이식한 오가노이드의 뉴런은 배양 접시의 뉴런보다 형태와 시냅스 특성이 더 복잡했다(Revah et al. 2022).


# 고처리량 스크리닝과 AI의 역할

오가노이드의 가장 흥미로운 미래 응용 중 하나는 고처리량 스크리닝(high-throughput screening) 플랫폼으로의 발전이다(Renner et al. 2020). 현재 오가노이드는 만드는 데 수개월이 걸리고, 분석에도 상당한 노력이 필요하다. 이를 더 빠르고, 더 작고, 더 표준화된 형태로 만들려는 노력이 이어지고 있다(Qian et al. 2016). 고처리량이란 한 번에 수백, 수천 개의 시료를 동시에 처리할 수 있다는 뜻으로, 신약 개발에서 수많은 화합물을 동시에 테스트할 때 자주 사용되는 접근이다. 표준 96웰 플레이트에서 중뇌 오가노이드를 자동으로 만들고 키우며 영상으로 분석하는 과정이 개발되었다(Renner et al. 2020). 형태형성인자 조합이 뇌 발달에 미치는 효과도 체계적으로 스크리닝되고 있다. 14가지 형태형성인자 조절 물질을 70일 동안 오가노이드에 처리한 스크린(Amin et al. 2024)과, 형태형성인자를 여러 시점, 농도, 조합으로 주고 단일 세포 RNA 시퀀싱으로 결과를 읽은 스크린(Sanchís-Calleja et al. 2025)이 그 예다. 오가노이드 기반 스크리닝이 더 넓게 쓰이면 인간 뇌 발달을 이해하기 위한 새로운 종류의 유전학적, 화학적 탐색이 가능해질 것이다.

인공지능(AI)과 오가노이드의 결합은 두 가지 방향에서 이 분야를 바꿀 수 있다. 첫째는 멀티오믹스(multi-omics) 데이터의 통합 분석이다. 오가노이드의 세포 하나에서 전사체와 chromatin accessibility(크로마틴 접근성)를 함께 측정할 수 있고(Fleck et al. 2023), 여기에 이미징 데이터를 더할 수도 있다. 이런 데이터를 통합하면 세포 상태를 더 완전하게 기술하고 세포 운명을 정하는 유전자 조절을 추론할 수 있다. 딥러닝 기반 모델들, 특히 attention 메커니즘을 쓰는 transformer 구조의 단일 세포 foundation model인 Geneformer(Theodoris et al. 2023)와 scGPT(Cui et al. 2024)가 이 역할을 맡기 시작했다. 약 3,000만 개(Geneformer)와 3,300만 개(scGPT)의 단일 세포 전사체로 미리 학습한 이 모델들은 세포 유형 분류와 새로운 데이터의 주석 달기에 쓰인다. 다만 추가 학습 없이 바로 쓰는 zero-shot 평가에서는 두 모델이 더 단순한 방법보다 못한 경우가 있었다(Kedzierska et al. 2025). 둘째는 실험 설계의 최적화다. 오가노이드에서 특정 세포 유형의 비율을 최대화하거나, 특정 발달 단계를 안정적으로 유도하는 최적의 형태형성인자 조합을 찾는 것은 탐색해야 할 조건 공간이 방대하다(Amin et al. 2024). AI 기반 능동 학습(active learning) 알고리즘들은 이전 실험의 결과를 학습하면서 다음에 시도해야 할 조건을 추천하는 방식으로 탐색을 효율화할 수 있다. HNOCA 같은 대규모 아틀라스는 새 오가노이드 프로토콜이 어떤 세포를 얼마나 비슷하게 만드는지 평가하는 기준이 된다(He et al. 2024, 27장).

네 부분으로 된 상행 체감각 어셈블로이드(human ascending somatosensory assembloid, hASA)는 현재 기술의 최전선을 보여주지만, 앞으로 넓어질 여지도 보여준다(Kim et al. 2025, 26장). 이 어셈블로이드가 재현한 것은 감각 신경, 척수, 시상, 피질로 이어지는 앞쪽가쪽 척수시상로 하나이고, 전체 감각 경로를 망라하려면 다른 감각 뉴런과 다른 경로가 더 필요하다(Kim et al. 2025). 통증 경로만 해도 통증을 억제하는 하행 조절 경로가 빠져 있다. 이 경로는 중뇌수도관주위회색질(periaqueductal gray, PAG)에서 연수의 rostral ventromedial medulla(RVM)를 거쳐 척수 등쪽 뿔로 내려가고(Heinricher et al. 2009), 전전두 피질과 앞쪽 띠 피질이 PAG로 입력을 보낸다(Livrizzi et al. 2026). 운동 경로를 완전히 재현하려면 소뇌와 기저핵의 운동 루프가 필요하다. 인지 기능을 연구하려면 해마-피질 연결이 필요하다. 이런 더 복잡한 어셈블로이드들은 기술적으로 어렵고 해석도 복잡하지만, 전체 신경 경로 수준에서의 연구를 가능하게 할 것이다. 이 어셈블로이드에서는 낱개 오가노이드에서 볼 수 없던 네 부분 사이의 동기화된 활동이 나타났으므로(Kim et al. 2025), 더 복잡한 어셈블로이드에서도 이런 현상을 찾아볼 수 있다. 미래의 어셈블로이드는 회로의 발달 가소성(developmental plasticity)을 연구하는 도구가 될 수 있다. 헤브 가소성(Hebbian plasticity)이란 "함께 활동하는 뉴런들 사이의 시냅스가 강화된다"는 원리다. 더 쉽게 말하면 "같이 발화하는 뉴런은 같이 연결된다(neurons that fire together, wire together)"는 규칙이다. 신경 오가노이드에서는 고빈도 자극 뒤에 시냅스 신호가 오래 강해지거나 약해지는 장기 강화(LTP)와 장기 억압(LTD)이 이미 기록되었다(Zafeiriou et al. 2020). 이런 가소성이 여러 영역을 이은 어셈블로이드의 회로에서도 작동하는지, 그것이 어떤 분자적 메커니즘을 통해 이루어지는지를 연구할 수 있을 것이다. 회로 발달에서 자발적 활동이 어떤 역할을 하는지, 감각 자극의 패턴이 회로의 정밀화에 어떻게 기여하는지 같은 질문들이 인간 세포를 대상으로 실험적으로 탐구될 수 있다.


# 의식과 윤리의 문제

과학적 가능성과 함께, 오가노이드 연구는 피할 수 없는 윤리적 질문들을 제기한다. 가장 근본적인 것은 의식(consciousness)의 가능성이다. 오가노이드가 점점 더 복잡해지고, 전기 활동이 활발해지고, 여러 영역의 회로가 통합되어 정교한 동기화 패턴을 보인다면, 어느 순간 우리는 이 조직이 어떤 형태의 감각 경험을 가질 가능성을 물어야 한다(Sawai et al. 2019). 배양 7~9개월 된 비유도 오가노이드 10개 가운데 4개에서는 빛을 비추면 발화가 줄어드는 뉴런이 기록되었다(Quadrato et al. 2017, 25장). 빛이 광수용체 유사 세포에 직접 작용했는지는 가리지 못했지만, 이런 결과는 오가노이드가 빛을 '경험'하는지라는 물음을 낳았다. 피질 오가노이드의 진동 활동이 조산아 뇌파의 특징을 닮았다는 연구(Trujillo et al. 2019)도 같은 논의에서 거론되었고, 그 해석에는 논란이 있었다(Sawai et al. 2019). International Society for Stem Cell Research(ISSCR)의 2021 지침은 의식이나 통증 지각에 필요한 복잡성, 성숙도, 감각계와의 연결을 지금의 어떤 배양계도 이루지 못했다고 보았다(Lovell-Badge et al. 2021). 인간 뇌에는 뉴런이 약 860억 개 있지만(Azevedo et al. 2009), 세포 수만으로 의식을 판단할 수는 없다. 스마트폰 하나가 수십억 개의 트랜지스터를 포함해도 의식을 갖지 않는 것과 같다. 오가노이드가 무언가를 "경험"하는지는 아직 철학적 논쟁 대상이다(Sawai et al. 2019). 그러나 이 질문은 과학이 발전하는 대로 다시 다루어져야 한다(Lovell-Badge et al. 2021).

배아 연구의 14일 규칙(14-day rule)은 인간 배아를 수정 뒤 14일 또는 원시선(primitive streak)이 생기는 때 가운데 먼저 오는 시점까지만 실험실에서 배양하게 하는 규칙이다. 사람에서는 14일 무렵 원시선이 생기며 낭배 형성(gastrulation)이 시작된다. 이 규칙은 ISSCR 같은 일부 지침이 채택하고 영국(1990년부터) 같은 몇몇 나라가 법으로 정한 것이어서, 나라마다 규제가 다르다. ISSCR 2021 지침은 14일을 넘는 배아 배양을 금지 항목에서 빼고, 학계와 규제 기관이 이끄는 사회적 논의를 거친 뒤 사안별 심사를 받게 했다(Lovell-Badge et al. 2021). 오가노이드는 법적으로 배아가 아니지만, 인간의 신경 조직을 배양한다는 점에서 유사한 윤리적 고려가 필요하다. 같은 지침은 중추신경계 오가노이드를 따로 심사해야 하는지 논의한 끝에 모든 오가노이드 연구를 특별 심사가 필요 없는 범주에 두고, 과학이 발전하면 다시 검토하기로 했다(Lovell-Badge et al. 2021). 키메라 모델의 경우는 더 복잡하다. 인간 세포가 동물의 중추신경계에 많이 기여하는 실험은 특히 우려되므로, 지침은 이런 실험을 단계마다 심사를 받으며 신중하게 진행하라고 권고한다(Lovell-Badge et al. 2021). 이런 윤리적 질문들은 오가노이드 기술을 더 신중하게, 더 투명하게, 그리고 더 넓은 사회적 논의 속에서 발전시켜야 한다는 요청이다. 인간 뇌 발달을 이해하려면 오가노이드 같은 도구가 필요하므로, 윤리적 고려를 연구의 한 부분으로 함께 다루어야 한다. 사람 줄기세포로 3차원 대뇌 조직을 만든 연구는 2008년에 있었고, 2013년에 Lancaster와 Knoblich가 이런 조직에 cerebral organoid라는 이름을 붙였다(Lancaster et al. 2013; Sawai et al. 2019, 25장). 그 뒤 10여 년 동안 영역 특이적 오가노이드, 네 개 영역을 연결하는 어셈블로이드, 177만 개 세포를 통합한 아틀라스가 나왔고, 인간 microglia 안의 인간 시냅스 단백질을 초해상도로 보는 일도 가능해졌다. 앞으로는 이 장에서 본 혈관화, 면역 세포 통합, 더 복잡한 어셈블로이드, 고처리량 스크리닝과 AI가 오가노이드 연구의 방향이 될 것이다.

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

Jin, M., Ma, Z., Zhang, H., Dang, R., Papetti, A. V., Stillitano, A. C., ... Jiang, P. (2025). Chimeric brain models to study human glial-neuronal and macroglial-microglial interactions. *Cell Reports*, 45(1), 116794. doi:10.1016/j.celrep.2025.116794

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
> **혈관화 오가노이드(vascularized organoid)**: 혈관 세포를 포함하도록 만들어진 오가노이드. 실제 뇌에서는 혈관이 산소와 영양분을 공급하므로 이를 재현하려는 시도가 이어지고 있으며, 전사인자 ETV2를 발현시켜 혈관 유사 구조를 만든 예가 있다(Cakir et al. 2019).
>
> **이종 이식(xenotransplantation)**: 인간 세포나 오가노이드를 다른 종 동물의 뇌에 이식하는 기법. 이 장의 키메라 뇌는 흩어진 전구세포를 이식했다. 이식된 인간 뉴런이 숙주의 신경 회로에 통합되어 기능하는지를 관찰할 수 있으며, 마우스 피질에 이식한 인간 피질 뉴런이 인간의 느린 성숙 일정을 그대로 따른 결과는 synaptic neoteny(neoteny는 유형성숙)가 뉴런 자체의 성질임을 시사했다(Linaro et al. 2019, 22장).
