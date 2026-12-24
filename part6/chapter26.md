# Chapter 26. 영역 특이적 오가노이드와 어셈블로이드

앞 장에서 살펴본 Lancaster와 Knoblich의 비유도 오가노이드는 높은 수준의 자가 조직화 능력을 보여주었지만 근본적인 문제를 안고 있었다. 세포가 어떤 뇌 영역의 정체성을 택할지가 예측 불가능하다는 것이다. 한 오가노이드 안에서 대뇌 피질을 닮은 부분, 맥락얼기(choroid plexus)를 닮은 부분, 심지어 망막을 닮은 부분이 뒤섞여 나타날 수 있었다. 이런 뒤섞임은 발달 생물학의 원리를 보여주는 증거이지만 연구 도구로서는 심각한 약점이었다. 만약 연구자의 질문이 대뇌 피질의 특정 세포 유형에 집중되어 있다면 오가노이드 안에서 피질이 아닌 세포들이 차지하는 비율은 순수한 잡음이 된다. 같은 프로토콜로 만든 오가노이드라도 배치마다 영역 구성이 달라지니, 실험 간 재현성도 낮아진다. 그 해법은 발달 생물학 자체에 이미 들어 있었다. 실제 배아 발달에서 뇌의 각 영역은 형태형성인자(morphogen)라는 신호 분자의 조합에 의해 정체성이 결정된다. 형태형성인자란 세포가 어떤 운명을 선택할지를 알려주는 화학 신호인데, 그 종류와 농도에 따라 세포는 전뇌가 될 수도, 중뇌가 될 수도, 마름뇌가 될 수도 있다. 이 원리를 오가노이드에 적용하면, 줄기세포에 특정 형태형성인자를 특정 시점에 처리하여 원하는 뇌 영역의 정체성을 유도할 수 있다. 이 방식을 유도(guided) 프로토콜이라고 한다. 비유도 프로토콜이 세포에게 알아서 자리를 찾으라고 한 것이라면 유도 프로토콜은 세포에게 구체적인 주소를 알려주는 것이다.


# 유도 프로토콜과 영역 특이적 오가노이드

발달 중인 신경관(neural tube)의 앞뒤 축(anteroposterior axis)에서는 WNT가 중뇌 쪽으로, 레티노산(retinoic acid, RA)이 마름뇌와 척수 쪽으로 정체성을 옮긴다. 등배 축(dorsoventral axis)에서는 등쪽의 BMP와 배쪽의 SHH(Sonic hedgehog)가 맞서, BMP가 우세하면 등쪽(dorsal) 정체성이, SHH가 우세하면 배쪽(ventral) 정체성이 유도된다. 두 축의 신호는 25장에서 자세히 다루었다. 이 두 축의 교차점이 뇌의 각 영역을 정의하므로 줄기세포에 처리하는 형태형성인자의 종류와 농도를 조절하면 연구자는 원하는 뇌 영역의 좌표를 세포에게 입력할 수 있다. 이 원리에 기반하여 여러 연구실에서 다양한 영역 특이적 오가노이드를 개발했다. 예를 들어 BMP7과 MEK 억제제를 함께 주면 시상 쪽으로, Activin A와 WNT 억제제를 주면 선조체의 기원인 외측 신경절융기 쪽으로 정체성이 기운다. Stanford University의 Sergiu Pașca 연구실은 human cortical spheroid(hCS)를 만들었는데 이 spheroid는 최소한의 형태형성인자로 등쪽 종뇌 정체성을 유도하여 피질 excitatory neuron(흥분성 뉴런)과 astrocyte(성상세포)를 균질하게 생산하는 시스템이었다(Pașca et al. 2015). 같은 연구실은 뒤에 이 배양물을 human cortical organoid(hCO)라고 부른다(Kim et al. 2025). 이 연구실은 Activin A, WNT 억제제 IWP-2, retinoid X 수용체 작용제 SR11237을 사용하여 배쪽 전뇌, 특히 외측 신경절융기(lateral ganglionic eminence, LGE) 정체성을 유도한 human striatal spheroid(hStrS)도 개발했다(Miura et al. 2020). 시상 오가노이드는 두 연구실이 따로 만들었다. Yale 대학교 In-Hyun Park 연구실은 insulin, BMP7과 MEK 억제제(PD0325901)로 human thalamic organoid(hThO)를 만들었고(Xiang et al. 2019), Pașca 연구실은 WNT 활성화제 CHIR, SHH 경로 작용제 SAG와 BMP7로 human diencephalic organoid(hDiO)를 만들었다(Kim et al. 2025). Pașca 연구실은 BMP4, CHIR, SB-431542로 시작해 BDNF, GDNF, NGF를 더하는 프로토콜로 배근 신경절(dorsal root ganglion, DRG)과 삼차 신경절의 감각 뉴런을 담은 감각 오가노이드(human somatosensory organoid, hSeO)도 만들었다(Kim et al. 2025). 각 오가노이드는 해당 뇌 영역의 마커 유전자를 발현하여 정체성이 확인되었다. 대표 마커로 보면 hCS는 FOXG1과 PAX6, hThO는 OTX2와 GBX2, hStrS는 DLX5와 DARPP32를 발현했다.

유도 프로토콜의 장점은 컸다. 재현성이 비유도 프로토콜보다 높았고(Yoon et al. 2019), 원하는 세포 유형의 순도가 높아 데이터 해석이 수월했다. 그러나 대가도 있었다. 형태형성인자의 처리가 세포의 자연스러운 다양화를 제한하기 때문에, 유도 오가노이드는 비유도 오가노이드에 비해 세포 유형의 다양성이 낮은 경향이 있었다. 그리고 더 근본적인 한계가 있었다. 실제 뇌에서 대뇌 피질은 시상으로부터 감각 정보를 받고 선조체로 축삭을 보내 동기 행동과 운동을 조절하며 반대쪽 반구의 피질과 뇌량(corpus callosum)을 거쳐 끊임없이 소통한다. 하나의 영역만 담은 오가노이드는 세포의 정체성은 재현할 수 있어도, 영역 간 연결과 회로의 형성은 재현할 수 없었다. 이 한계를 넘어서기 위한 아이디어가 어셈블로이드(assembloid)다.


# 영역을 잇는 어셈블로이드

어셈블로이드는 서로 다른 뇌 영역을 모방한 오가노이드들을 각각 따로 만든 다음 두 개 이상을 물리적으로 붙여 만든다. 붙여놓으면 경계에서 융합이 일어나고 한쪽 오가노이드의 뉴런들이 다른 쪽으로 축삭을 뻗어 시냅스를 형성한다. 마치 레고 블록으로 각 뇌 영역을 따로 만든 다음, 완성된 블록들을 서로 연결하는 것이다. 각 블록의 정체성은 유도 프로토콜로 보장하되, 블록 사이의 연결은 뉴런의 내재적 프로그램이 알아서 만들어낸다. Pașca는 2018년 Nature 리뷰에서 이 개념에 brain assembloid라는 이름을 붙여 체계적으로 제시하면서 인간 뇌의 회로를 시험관 안에서 재구성하려는 새로운 방향을 제안했다. 이미 2017년에 등쪽 전뇌와 배쪽 전뇌를 닮은 오가노이드를 붙여 interneuron이 피질 쪽으로 이주하는 과정을 재현한 연구가 여러 연구실에서 나왔다(Birey et al. 2017; Bagley et al. 2017; 자세한 내용은 31장). 시상과 피질 사이의 축삭 연결은 2019년에 같은 융합 방식으로 재현되었다(Xiang et al. 2019). 연구진은 인간 배아줄기세포(hESC)에서 hThO를 분화시킨 뒤, 같은 연구실의 피질 오가노이드(hCO)와 물리적으로 붙여놓았다. 융합 후 6일 안에 시상 뉴런의 축삭이 피질 오가노이드의 반대쪽 끝까지 자라 들어갔고 피질 뉴런의 축삭도 시상 쪽으로 자라 들어갔다. 실제 뇌에서 시상은 감각 정보를 피질로 중계하고 피질은 시상으로 되먹임 신호를 보낸다. 이 쌍방향 투사(reciprocal projection)가 시험관 속에서 재현된 것이다. 시상 오가노이드의 뉴런들은 VGLUT2를 발현하는 glutamatergic(글루탐산성) 세포였는데 이 성질은 실제 시상 뉴런이 주로 흥분성이라는 해부학적 사실과 일치했다. 시상 뉴런의 축삭은 피질 오가노이드에서 radial glia가 모인 증식 구역을 피하고 분화한 뉴런이 있는 바깥 구역으로 뻗었다. 이 양상은 발달 중인 뇌에서 시상-피질 축삭이 표적을 찾는 방식과 닮았다(그림 7-2).


# 피질-선조체 회로의 재현

피질-선조체 어셈블로이드는 2020년에 만들어졌다(Miura et al. 2020). 선조체는 기저핵(basal ganglia)의 핵심 구조로, 피질로부터 입력을 받아 운동의 개시와 억제를 조절한다. 연구진은 Activin A, IWP-2, SR11237을 사용하여 LGE 정체성을 가진 hStrS를 분화시켰고 분화 80~90일에는 NeuN 양성 뉴런의 최대 30%가 medium spiny neuron(MSN, 중형 가시 뉴런)의 마커 DARPP32를 발현했다. MSN은 선조체를 구성하는 주된 뉴런 유형으로, 피질로부터 오는 흥분성 신호를 받아 억제성 출력으로 변환하는 세포다(세포 분류는 17장). 피질 spheroid(hCS)와 hStrS를 융합한 어셈블로이드에서는 융합 후 21일 동안 피질 뉴런의 축삭이 선조체 쪽으로 점점 더 많이 자라 들어갔다. 그러나 반대 방향, 즉 선조체에서 피질로의 역방향 투사는 거의 없었다. 이 방향은 실제 뇌의 회로와 같다. 실제 뇌에서도 피질 뉴런은 선조체로 축삭을 보내지만 선조체에서 피질로 바로 가는 투사는 없다. 오가노이드의 뉴런들이 이 비대칭적 연결 패턴을 스스로 만들었다는 결과는 시험관 속에서도 어느 정도 표적 특이성을 가진 연결이 생긴다는 뜻이다. 여기서 "축삭 유도(axon guidance)"란 뉴런의 긴 팔(축삭)이 목표 세포를 찾아가는 과정인데, 축삭 끝의 성장 원뿔(growth cone)이 끌어당기거나 밀어내는 화학 신호를 감지해 방향을 정한다. 연구진은 광유전학(optogenetics)을 사용하여 피질 뉴런을 빛으로 자극했을 때 선조체 뉴런에서 칼슘 신호가 나타나는 것을 확인했다. 이 반응은 glutamate 수용체 길항제 NBQX와 APV로 막혀, 피질에서 선조체로 가는 glutamatergic 시냅스 전달이 반응의 일부를 매개함을 시사했다. 나아가 22q13.3 결실 증후군(Phelan-McDermid syndrome) 환자 3명의 세포로 어셈블로이드를 만들었을 때 선조체 쪽 뉴런의 칼슘 스파이크 수가 대조군보다 늘었다. 이 증가는 hStrS만 따로 키웠을 때는 나타나지 않았고 세포 사이 활동의 동기화는 hStrS와 어셈블로이드 모두에서 줄었다. 이 결과는 이 시스템이 신경발달 질환의 회로 수준 결함을 포착할 수 있음을 보여주었다.


# 네 영역을 잇는 감각 경로 어셈블로이드

네 영역을 이은 어셈블로이드로는 인간 상행 체감각 경로 어셈블로이드(human ascending somatosensory assembloid, hASA)가 있다(Kim et al. 2025). 이 연구진은 네 개의 서로 다른 오가노이드를 연결하여, 실제 감각 신호가 몸에서 뇌까지 전달되는 전체 경로를 시험관 속에서 재현하려 했다. 감각 오가노이드(hSeO), 등쪽 척수 오가노이드(human dorsal spinal cord organoid, hdSpO), 간뇌(시상) 오가노이드(hDiO), 그리고 피질 오가노이드(hCO)가 순서대로 연결된 이 구조는, 손가락 끝의 통증 수용체에서 시작하여 척수, 시상을 거쳐 대뇌 피질에 도달하는 실제 감각 경로를 모방한 것이다. 감각 오가노이드의 뉴런은 캡사이신(capsaicin, 고추의 매운맛 성분으로 TRPV1 수용체를 활성화하는 물질)과 P2X3 수용체 작용제 αβ-MeATP에 반응했다. 네 부분 어셈블로이드에 αβ-MeATP를 처리하면 네 영역 모두의 뉴런에서 칼슘 농도가 올랐고 붙이지 않은 오가노이드에서는 감각 오가노이드의 뉴런만 반응했다. 감각 오가노이드에만 빛으로 glutamate를 풀어 자극해도 나머지 세 영역에서 칼슘이 올랐다. 이 결과는 네 영역을 관통하는 다시냅스 경로(polysynaptic pathway)를 따라 신호가 전달됨을 시사한다. 감각 오가노이드의 뉴런들은 마우스 감각 뉴런과는 다른 약리학적 반응도 보였다. P2X3 수용체 길항제인 TNP-ATP는 마우스 배근 신경절의 칼슘 반응을 농도에 따라 막았지만 감각 오가노이드의 반응에는 유의한 효과가 없었다. 이 차이는 영장류 P2X3 수용체의 아미노산 차이와 맞으며 연구진은 이를 이 어셈블로이드가 담는 인간 특이적 특성의 예로 들었다.

이 어셈블로이드의 질환 모델링 능력은 *SCN9A* 유전자로 시험되었다. *SCN9A*는 나트륨 채널 Nav1.7을 코딩하는 유전자로, 통증 신호 전달에 필수적이다. 이 유전자의 loss-of-function(LoF) 변이를 가진 사람은 통증을 느끼지 못하고 gain-of-function(GoF) 변이를 가진 사람은 극단적인 통증을 경험한다. 이온 채널 유전자에서 변이의 방향이 반대 표현형을 만드는 원리는 21장에서 *SCN2A*로 다룬다. 실제로 *SCN9A* LoF 변이를 가진 사람은 불에 데거나 골절이 생겨도 통증을 느끼지 못해 더 위험할 수 있다. 정상 hASA의 네 영역이 함께 활동한다는 사실은 칼슘 영상과 세포외 기록으로 확인되었다. 연구진은 CRISPR로 *SCN9A*에 frameshift 변이를 넣은 knockout iPS 세포를 만들었다. 이 세포로 만든 감각 오가노이드에서는 자발적 칼슘 활동의 빈도가 줄었다. 같은 knockout iPS 세포로 만든 hASA에서는 칼슘 영상으로 잰 네 영역 사이의 활동 상관이 융합 후 74~111일에 대조군보다 낮아, 회로 전체의 동기화가 손상되었다. 반대로 발작성 극심 통증 장애(paroxysmal extreme pain disorder)와 연관된 GoF 변이 T1464I를 이형접합(heterozygous)으로 넣은 iPS 세포로 만든 감각 오가노이드에서는 감각 뉴런의 흥분성이 증가했다. 같은 변이 iPS 세포로 만든 hASA는 융합 후 98일에 영역 사이의 활동 상관이 대조군보다 높아 과동기화(hypersynchrony)를 보였다. 유전자 수준의 변화가 회로 수준의 기능 변화로 이어지는 과정을 인간 세포로 직접 관찰할 수 있게 된 것이다.


# 어셈블로이드가 보여준 원리와 남은 한계

시상-피질, 피질-선조체, 감각-척수-시상-피질이라는 세 가지 어셈블로이드 시스템이 공통적으로 보여준 원리가 있다. 첫째, 뉴런의 축삭은 적절한 표적을 선택적으로 찾아간다. 피질 뉴런은 선조체로 축삭을 보내지만 역방향은 형성되지 않고 척수 오가노이드의 뉴런은 감각 오가노이드보다 시상 오가노이드 쪽으로 더 많이 투사했다. 감각 오가노이드를 피질 오가노이드에 바로 붙이면 투사가 조금만 생기고 시간이 지나도 늘지 않았다. 시험관 속에서도 영역 사이의 기본 투사 일부가 스스로 생긴다는 것이다. 둘째, 형성된 연결은 기능적 시냅스를 포함한다. 한쪽 영역을 자극하면 다른 쪽 영역에서 반응이 나타난다. 셋째, 인간 세포의 고유한 특성이 보존된다. 감각 오가노이드의 약리학적 반응은 마우스와 달랐고 사람 환자에게서 찾은 병원성 변이의 효과를 인간 회로 맥락에서 관찰할 수 있었다. 이 장의 어셈블로이드도 한계를 보였다. 감각 경로 어셈블로이드(hASA)의 감각 뉴런은 수용체 발현이 아직 제한적이어서 감각 자극에 반응하는 폭이 좁았고 연구진은 그 원인의 일부를 발달 단계에서 찾았다(Kim et al. 2025). 선조체 spheroid(hStrS)에서는 실제 선조체의 패치(striosome)와 매트릭스(matrix) 구조가 관찰되지 않았다(Miura et al. 2020). 가장 근본적인 문제로 꼽히는 성숙도와 층 구조, 혈관과 microglia(미세아교세포)의 부재 같은 오가노이드 일반의 한계와 극복 방향은 28장에서 다룬다. 다음 장에서 우리는 이 오가노이드들이 실제 인간 뇌를 얼마나 잘 재현하는지를 검증하는 문제에 직면한다.

---

References

Bagley, J. A., Reumann, D., Bian, S., Lévi-Strauss, J., & Knoblich, J. A. (2017). Fused cerebral organoids model interactions between brain regions. *Nature Methods*, 14(7), 743-751. doi:10.1038/nmeth.4304

Birey, F., Andersen, J., Makinson, C. D., Islam, S., Wei, W., Huber, N., Fan, H. C., Cordes Metzler, K. R., Panagiotakos, G., Thom, N., O'Rourke, N. A., Steinmetz, L. M., Bernstein, J. A., Hallmayer, J., Huguenard, J. R., & Pașca, S. P. (2017). Assembly of functionally integrated human forebrain spheroids. *Nature*, 545, 54-59. doi:10.1038/nature22330

Kim, J., Imaizumi, K., Jurjuț, O., Kelley, K. W., Wang, D., Thete, M. V., Hudacova, Z., Amin, N. D., Levy, R. J., Scherrer, G., & Pașca, S. P. (2025). Human assembloid model of the ascending neural sensory pathway. *Nature*, 642(8066), 143-153. doi:10.1038/s41586-025-08808-3

Miura, Y., Li, M.-Y., Birey, F., Ikeda, K., Revah, O., Thete, M. V., Park, J.-Y., Puno, A., Lee, S. H., Porteus, M. H., & Pașca, S. P. (2020). Generation of human striatal organoids and cortico-striatal assembloids from human pluripotent stem cells. *Nature Biotechnology*, 38(12), 1421-1430. doi:10.1038/s41587-020-00763-w

Pașca, A. M., Sloan, S. A., Clarke, L. E., Tian, Y., Makinson, C. D., Huber, N., Kim, C. H., Park, J.-Y., O'Rourke, N. A., Nguyen, K. D., Smith, S. J., Huguenard, J. R., Geschwind, D. H., Barres, B. A., & Pașca, S. P. (2015). Functional cortical neurons and astrocytes from human pluripotent stem cells in 3D culture. *Nature Methods*, 12(7), 671-678. doi:10.1038/nmeth.3415

Pașca, S. P. (2018). The rise of three-dimensional human brain cultures. *Nature*, 553(7689), 437-445. doi:10.1038/nature25032

Xiang, Y., Tanaka, Y., Cakir, B., Patterson, B., Kim, K.-Y., Sun, P., Kang, Y.-J., Zhong, M., Liu, X., Patra, P., Lee, S.-H., Weissman, S. M., & Park, I.-H. (2019). hESC-derived thalamic organoids form reciprocal projections when fused with cortical organoids. *Cell Stem Cell*, 24(3), 487-497.e7. doi:10.1016/j.stem.2018.12.015

Yoon, S.-J., Elahi, L. S., Pașca, A. M., Marton, R. M., Gordon, A., Revah, O., Miura, Y., Walczak, E. M., Holdgate, G. M., Fan, H. C., Huguenard, J. R., Geschwind, D. H., & Pașca, S. P. (2019). Reliability of human cortical organoid generation. *Nature Methods*, 16, 75-78. doi:10.1038/s41592-018-0255-0


---

> **주요 용어 안내**
>
> **어셈블로이드(assembloid)**: 서로 다른 뇌 영역을 모방하는 오가노이드들을 물리적으로 융합시켜, 영역 간 신경 회로를 재현한 3차원 모델. 피질-선조체, 시상-피질 어셈블로이드 등이 만들어졌다.
>
> **영역 특이적 오가노이드(region-specific organoid)**: 특정 뇌 영역의 세포 유형만 선택적으로 만들어지도록 배양 조건을 조절한 오가노이드. SHH, WNT, BMP 같은 신호 분자의 농도를 조절하여 피질, 시상, 선조체 등을 모방한다.
>
> **뉴런 이주(neuronal migration)**: 배쪽 전뇌와 등쪽 전뇌의 오가노이드를 붙인 어셈블로이드에서는 interneuron이 배쪽에서 피질 쪽으로 이주한다. 자세한 내용은 31장에서 다룬다.
