# Chapter 30. Perturb-seq: 유전자 기능의 대규모 해부

오랫동안 유전자 기능 연구는 한 번에 유전자 하나를 다루었다. 연구자 한 명이 한 개의 유전자를 골라 그것을 없애거나 과발현시키는 세포주를 만들고 몇 달에 걸쳐 그 결과를 분석했다. 이 방식은 실제로 효과가 있었다. 많은 유전자의 기능이 이런 방식으로 밝혀졌고 분자생물학의 지식 체계 상당 부분이 이 접근법의 산물이다. 그런데 엑솜 시퀀싱(whole-exome sequencing, WES) 연구의 표본이 커지면서 상황이 달라졌다. 자폐스펙트럼장애(autism spectrum disorder, ASD)의 위험 유전자는 2014년 연구에서 FDR 0.1 미만 33개와 FDR 0.3 미만 107개였고(De Rubeis et al. 2014), 35,584명을 분석한 2020년 연구에서는 FDR 0.1 이하 102개였다(Satterstrom et al. 2020; [Chapter 19](../part4/chapter19.md)). 유전자를 찾는 속도는 표본이 커지면서 빨라졌지만 유전자 기능을 검증하는 속도는 그대로였다. 한 번에 한 유전자를 다루는 방식으로는 이 격차를 줄이기 어려웠다. Part 7의 앞 장이 RNA 분자를 더 길게 읽어 전사체 지도를 정밀하게 만드는 데 초점을 두었다면 이 장과 다음 장은 그 지도를 시험해 보는 이야기다. 관찰 기술은 어떤 세포에서 어떤 유전자가 켜져 있는지 알려준다. 그러나 그 유전자가 원인인지 결과인지, 세포의 운명을 실제로 바꾸는지까지 알려주지는 못한다. Perturb-seq는 유전자를 체계적으로 건드리고 그 결과를 단일 세포 전사체로 읽어 지도 위의 표식을 기능적 인과관계의 질문으로 바꾸는 기술이다.


# 한 번에 하나씩의 한계

ASD와 연관된 유전자 후보가 200개 있다고 가정하자. 숙련된 연구자 한 명이 하나의 유전자를 인간 유도만능줄기세포(induced pluripotent stem cell, iPSC) 유래 뉴런에서 검증하는 데 평균 2년이 걸린다고 하면 200개 유전자를 다 검증하는 데 한 사람이 400년이 필요하다는 계산이 나온다. 물론 여러 연구실이 동시에 일하고 있으니 현실은 그보다 빠르지만 그럼에도 새로운 유전자가 발견되는 속도를 따라잡기에는 역부족이다. 한 번에 한 유전자만 연구해서는 볼 수 없는 것들이 있다. 서로 다른 유전자들이 어떻게 비슷한 세포 변화를 일으키는지, 즉 기능적 수렴(functional convergence, [Chapter 19](../part4/chapter19.md))의 구조는 개별 연구를 아무리 쌓아도 보이지 않는다. 수백 개의 퍼즐 조각을 하나씩 들여다보는 방식으로는 퍼즐 전체의 그림을 볼 수 없는 것과 같다. 또 다른 문제는 세포의 불투명성이다. 전통적인 기능 연구에서는 유전자를 제거하거나 과발현시킨 뒤 연구자가 미리 상상한 몇 가지 표현형을 검사한다. 세포의 생존율이 달라지는가, 특정 단백질의 양이 변하는가, 세포 형태가 달라지는가 같은 것들이다. 그런데 세포는 연구자가 상상하지 못한 방식으로 반응할 수 있다. 예상치 못한 신호전달 경로가 활성화되거나 전혀 연관이 없어 보이던 유전자들의 발현이 바뀌거나 세포가 서서히 다른 운명으로 방향을 틀 수도 있다. 이런 변화는 특정 표현형을 겨냥한 단일 실험으로는 잡아낼 수 없고 편향되지 않은 전체 전사체(transcriptome) 수준의 측정이 필요하다.

그리고 뇌는 유독 이 문제가 심각한 장기다. 살아 있는 사람의 뇌 조직은 수술 때 일부만 얻을 수 있어서 뇌 유전체 연구는 대부분 사후 조직에 의존한다([Chapter 1](../part1/chapter1.md)). 사후 조직은 유전자 발현 양상을 보여 주지만 이미 죽은 조직에서는 CRISPR로 유전자를 바꿀 수도, 그 결과를 관찰할 수도 없다. 마우스 모델이 있기는 하지만 인간에서 크게 늘어난 구조와 세포는 마우스에서 그대로 재현되지 않는다. 예를 들어 인간 태아 피질에는 두꺼운 바깥쪽 뇌실하대(outer subventricular zone, outer SVZ)가 있고 그 안에 outer radial glia(바깥쪽 방사 글리아, oRG)가 많지만 마우스에는 뚜렷한 outer SVZ가 없고 oRG도 드물다(그림 3-3). 인간 iPSC 유래 뉴런이나 뇌 오가노이드는 이 공백을 부분적으로 메워주지만 이 시스템에서 수백 개의 유전자를 하나씩 연구하는 것은 여전히 비현실적이었다. 수백 개의 유전자 교란(perturbation)을 동시에 진행하면서도 각각의 교란이 세포 수준에서 어떤 효과를 냈는지를 개별적으로 측정할 수 있을까? 마치 수천 명의 학생들에게 각각 다른 문제를 동시에 풀게 하면서 나중에 누가 어떤 문제를 풀었는지와 그 풀이 과정을 모두 분리해서 채점할 수 있어야 하는 것이다.


# Perturb-seq의 설계와 첫 실험

그 질문에 대한 답으로 2016년 12월 Cell의 같은 호에 pooled CRISPR 스크린을 단일 세포 RNA 시퀀싱으로 읽는 논문 세 편이 실렸다. 두 편은 같은 lentivirus 벡터를 함께 설계해 쓰고 이 방법을 Perturb-seq라고 불렀고(Dixit et al. 2016; Adamson et al. 2016) 다른 한 편은 비슷한 방법을 CRISP-seq라고 불렀다(Jaitin et al. 2016). 이 방법은 이미 있던 두 기술을 결합했다. 하나는 pooled CRISPR 스크린이고 다른 하나는 단일 세포 RNA 시퀀싱(single-cell RNA sequencing, scRNA-seq)이다. Pooled 스크린은 수백에서 수천 개의 서로 다른 유전자를 표적으로 하는 guide RNA(gRNA)를 한꺼번에 세포 집단에 넣는 방식이다. 세포에는 gRNA를 lentivirus에 실어 넣는데 세포 하나에 들어가는 바이러스 수(감염 다중도, multiplicity of infection, MOI)를 낮추면 세포마다 유전자 하나를, 높이면 여러 유전자를 함께 교란할 수 있다(Dixit et al. 2016). 그 결과 서로 다른 세포가 서로 다른 유전자를 교란당한 모자이크 집단이 만들어진다. 이것만으로는 어느 세포가 어느 유전자를 교란당했는지 알기 어렵고 각 교란이 어떤 전사체 변화를 일으켰는지 알 수 없다. 그런데 gRNA는 RNA polymerase III가 만드는 RNA라서 poly(A) 꼬리가 없고 당시의 scRNA-seq에서 잡히지 않았다(Datlinger et al. 2017). 그래서 Perturb-seq 벡터는 gRNA와 함께 RNA polymerase II가 만드는 별도의 transcript를 발현시키고 poly(A)가 붙은 이 transcript 안에 gRNA마다 다른 guide barcode(GBC)를 넣었다(Dixit et al. 2016). 단일 세포 RNA 시퀀싱은 세포의 mRNA와 함께 GBC에도 같은 세포 바코드를 붙이므로(droplet과 세포 바코드는 그림 5-1) 각 세포의 전사체를 읽을 때 그 세포가 어떤 gRNA를 받았는지, 즉 어떤 유전자가 교란되었는지도 알 수 있다. 교란의 정체와 교란의 결과를 단일 세포 수준에서 동시에 읽어내는 것이다. 이듬해 나온 CROP-seq는 별도의 바코드 대신 gRNA를 poly(A) transcript 안에 넣어 gRNA 서열 자체를 읽었다(Datlinger et al. 2017).

Dixit et al. (2016)의 여섯 번의 실험에서 분석한 세포는 모두 200,000개였다. Cas9를 발현하는 마우스의 골수에서 얻은 수지상세포(bone marrow-derived dendritic cell, BMDC)에서는 전사인자(transcription factor) 24개를 교란하고 lipopolysaccharide(LPS)로 자극하기 전과 자극 3시간 뒤의 전사체를 읽었다. 사람 세포주 K562에서는 전사인자 14개와 세포 주기 조절 유전자 10개를 따로 교란했다. 이 실험들은 Cas9로 DNA를 잘라 유전자를 망가뜨리는 knockout 방식이었고 같은 호의 Adamson et al. (2016)은 같은 틀을 다음 절의 CRISPRi와 결합해 unfolded protein response를 분석했다. 그때까지 pooled 스크린은 세포 증식, 약물 내성, 표지 단백질 발현처럼 단순한 표현형만 읽었으므로 교란마다 전사체 전체를 읽은 것이 이 연구들의 새로운 점이었다. 또한 이 논문은 MIMOSCA(Multi-Input-Multi-Output-Single-Cell-Analysis)라는 계산 분석 틀도 함께 제시했는데 이 틀로 개별 교란의 효과와 두 유전자 이상을 함께 교란했을 때 나타나는 유전 상호작용(genetic interaction)을 분석할 수 있었다. 수지상세포 실험의 MOI는 약 1.4로 추정되었고 GBC가 둘 이상 검출된 세포를 버리지 않고 이 분석에 썼다. 하나의 논문이 실험 플랫폼과 계산 틀을 함께 제시한 셈이었다.


# Cas9 knockout, CRISPRi, CRISPRa의 차이

Perturb-seq와 다른 pooled 스크린에는 DNA를 자르는 Cas9 knockout 말고도 CRISPR 간섭(CRISPR interference, CRISPRi)과 CRISPR 활성화(CRISPR activation, CRISPRa)가 쓰인다. Cas9는 gRNA가 가리킨 자리에서 DNA를 자르고 세포가 끊긴 DNA를 이으면서 짧은 insertion이나 deletion(indel)이 생긴다(Tian et al. 2019). Indel이 frameshift 변이를 일으키면 유전자 기능이 망가지고 이것이 knockout이다. 그런데 같은 gRNA를 받은 세포라도 결과가 세포마다 달라서 틀이 맞는 결실(in-frame deletion)이 생기거나 변이가 생기지 않은 세포에서는 유전자가 기능을 유지할 수 있다(Jaitin et al. 2016). 스크리닝에서 이런 불균일성은 잡음(noise)이 된다. CRISPRi는 DNA를 자르지 않는다. 절단 활성이 없는 Cas9(dCas9)에 전사 억제 도메인인 KRAB을 붙이고 gRNA로 이 복합체를 유전자의 전사 시작점(transcription start site, TSS) 근처에 보낸다(Gilbert et al. 2013, 2014). 세균에서는 dCas9만 붙여도 RNA polymerase가 붙거나 나아가는 것을 물리적으로 막아 전사가 크게 줄지만 사람 세포에서는 억제가 약했다. KRAB처럼 억제성 크로마틴 조절 복합체를 불러들이는 도메인을 붙이면 억제가 강해진다(Gilbert et al. 2013). 억제는 dCas9-KRAB이 TSS 기준 −50~+300 bp에 붙을 때 가장 강하며 보통 발현을 90~99% 줄인다(Gilbert et al. 2014). DNA 서열은 바뀌지 않지만 유전자 발현은 크게 억제된다. Knockout이 유전자를 파괴하는 것이라면 CRISPRi는 유전자를 침묵시키는 것이다. 전기 스위치로 비유하면 knockout은 전선을 아예 끊어버리는 것이고 CRISPRi는 스위치를 끈 채로 두는 것이다. 둘 다 불이 꺼지지만 전선은 매번 다르게 끊겨 결과가 들쑥날쑥하다. CRISPRi는 세포마다 다른 indel을 남기지 않아 knockdown이 강하고 고르게 일어나지만(Adamson et al. 2016) 억제 정도는 gRNA와 표적 자리에 따라 다르고(Gilbert et al. 2013) 같은 gRNA를 받은 세포 사이에서도 고르지 않을 때가 있다(Tian et al. 2021). CRISPRa는 반대 방향이다. 억제 도메인 대신 전사 활성화 도메인을 dCas9에 붙여 원하는 유전자의 발현을 높이며 gRNA는 TSS보다 위쪽인 −400~−50 bp를 겨냥한다(Gilbert et al. 2013, 2014). CRISPRi가 loss-of-function(LoF)을 체계적으로 연구하는 도구라면 CRISPRa는 gain-of-function(GoF)을 연구하는 상보적 도구다. 두 기술을 함께 사용하면 특정 유전자가 없을 때 무슨 일이 일어나는지와 그 유전자가 과도하게 활성화될 때 무슨 일이 일어나는지를 동시에 물어볼 수 있다.


# 인간 iPSC 유래 뉴런의 유전체 규모 CRISPRi와 CRISPRa 스크린

뉴런에서 스크린을 할 때 첫 번째 장벽은 뉴런이 분열하지 않는다는 점이다. 그때까지 CRISPR 스크린은 대부분 암세포주처럼 분열하는 세포에서 했다(Tian et al. 2019). 두 번째 장벽은 규모다. 유전체 규모 스크린에서는 라이브러리의 gRNA 하나마다 약 1,000개의 세포를 쓰는데(Tian et al. 2021), iPSC에서 만든 뉴런은 분화 과정을 거쳐야 하므로 이만한 수를 갖추는 데 분열하는 세포주보다 손이 더 간다. Kampmann 연구실은 2019년에 약물 표적이 될 수 있는 유전자 2,325개를 겨냥한 CRISPRi 스크린을 iPSC 유래 뉴런에서 보고했고 이것을 iPSC에서 분화시킨 인간 세포 유형에서 처음 만든 대규모 CRISPR 스크린 플랫폼이라고 적었다(Tian et al. 2019). 2021년 연구는 표적을 단백질을 만드는 모든 유전자로 넓혀 CRISPRi와 CRISPRa 스크린을 모두 했고 저자들은 이것이 인간 뉴런에서 한 첫 유전체 규모 CRISPR 스크린이라고 적었다(Tian et al. 2021). 이 스크린은 doxycycline으로 마우스 neurogenin 2(Ngn2)를 발현시켜 만드는 뉴런을 썼다. Ngn2는 신경 분화를 일으키는 전사인자인데 이 유전자 하나를 인간 줄기세포에 강제로 발현시키면 2주 안에 비교적 균질한 excitatory neuron(흥분성 뉴런)이 많이 만들어진다(Zhang et al. 2013). 분화가 효율적이고 균일해야 유전체 규모 스크린을 할 수 있다.

연구진은 CRISPRi용과 CRISPRa용 iPSC 주를 각각 만들어 두 방식의 스크린을 따로 진행했다. 생존 스크린에서는 iPSC에 유전체 규모 gRNA 라이브러리를 넣고 뉴런으로 분화시킨 뒤 분화 시작 3일 전(Day −3)의 iPSC와 분화 10일째 뉴런의 gRNA 빈도를 비교했다. 빈도가 줄어든 gRNA는 그 유전자의 knockdown이나 과발현이 뉴런을 죽였다는 뜻이고 늘어난 gRNA는 뉴런을 살렸다는 뜻이다. CRISPRi 생존 스크린은 단백질을 만드는 유전자 약 19,000개를 겨냥해 knockdown이 뉴런 생존을 해치거나 돕는 유전자를 찾았고 CRISPRa 생존 스크린은 과발현이 뉴런 생존을 해치거나 돕는 유전자를 찾았다. 두 스크린의 hit은 겹치는 것이 적어서 서로 다른 정보를 주었다. CRISPRi에서 knockdown이 뉴런에 독성을 보인 상위 10개 유전자에는 산화 스트레스를 막는 superoxide dismutase의 유전자 *SOD1*과 *SOD2*가 있었는데 이 두 유전자는 앞선 스크린들에서 만능줄기세포와 암세포에는 널리 필수적이지 않았다. Knockdown이 독성을 보인 상위 hit에는 V-ATPase(vacuolar ATPase) 복합체의 소단위(subunit) 유전자들도 있었다. V-ATPase의 기능 장애는 신경퇴행성 질환을 일으킬 수 있다. Gene Ontology 분석에서는 콜레스테롤 생합성, 철 항상성, 단백질 접힘(protein folding), mRNA 처리, 자가포식(autophagy) 경로도 뉴런 생존에 필요한 것으로 나왔다.

연구진은 산화 스트레스에 대한 뉴런의 반응을 두 방식의 유전체 규모 스크린으로 보았다. 표준 뉴런 배지(+AO)에는 vitamin E, superoxide dismutase, catalase, glutathione 같은 항산화제가 들어 있어서 이것들을 뺀 배지(−AO)에서 기르면 약한 만성 산화 스트레스가 생긴다. 첫째는 −AO 배지에서 뉴런을 10일 동안 기른 뒤 gRNA 빈도로 생존을 읽은 CRISPRi와 CRISPRa 생존 스크린이다. 둘째는 분화 10일째 CRISPRi 뉴런을 반응성 산소종(reactive oxygen species, ROS) 지시약 CellROX나 지질 과산화(lipid peroxidation) 지시약 Liperfluo로 염색하고 fluorescence-activated cell sorting(FACS)으로 신호가 높은 40%와 낮은 40%를 나눈 뒤 두 무리의 gRNA 빈도를 비교한 표현형 스크린이다. 가장 눈에 띈 발견은 prosaposin을 만드는 유전자 [*PSAP*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=PSAP)와 관련된 것이었다. Prosaposin은 lysosome(리소좀)에서 잘려 glycosphingolipid 분해를 돕는 saposin 네 개가 되는 단백질이다. *PSAP* knockdown은 ROS 스크린과 지질 과산화 스크린 모두에서 신호를 가장 크게 높인 hit 가운데 하나였다. 연구진은 이 결과를 *PSAP* knockout iPSC 클론에서 분화시킨 뉴런으로 다시 확인했다. Knockout 뉴런에서는 ROS와 지질 과산화가 늘었다. 이 뉴런은 표준 배지에서는 2주 동안 생존에 문제가 없었지만 항산화제가 없는 배지에서는 11일째 무렵부터 많이 죽어 14일째에는 모두 죽었다. *PSAP*를 knockout하거나 CRISPRi로 줄인 다른 다섯 세포 유형, 곧 HEK293 세포, iPSC, iPSC에서 분화시킨 neural progenitor cell (NPC), astrocyte(성상세포), microglia(미세아교세포)에서는 ROS가 늘지 않았다(iPSC는 knockout, 나머지는 knockdown).

*PSAP* knockout 뉴런에서는 lysosome의 glycosphingolipid 분해가 막혔고 노화의 특징인 lipofuscin이 생겼다. Lipofuscin은 과산화된 지질, 단백질, 금속이 뉴런 같은 분열 후 세포의 lysosome에 뭉친 불용성 응집체다. Lipofuscin에는 철이 쌓이고 쌓인 철은 Fenton 반응으로 ROS를 만든다고 제안되어 왔다. 실제로 *PSAP*를 잃은 뉴런에서는 다른 세포와 달리 철이 늘었고 이 철은 lysosome에 있었으며 철 킬레이터로 일부 되돌아갔다. 항산화제가 없는 배지에서는 knockout 뉴런의 lysosome에서 지질 과산화가 크게 늘었다. 이 뉴런의 죽음은 apoptosis를 막는 pan-caspase 억제제 Z-VAD-FMK로는 줄지 않았고 철 킬레이터 deferoxamine(DFO)과 지질 과산화 억제제 ferrostatin-1로는 완전히 막혔다. 연구진은 이 결과를 ferroptosis로 해석했다. Ferroptosis는 철에 의존하는 지질 과산화로 일어나는, apoptosis가 아닌 세포 사멸이다(ferro-는 철을 뜻한다). 저자들은 이 결과를 뉴런에서 lysosome 기능, 지질 항상성, 산화 스트레스, ferroptosis 사이의 새로운 연결로 보았다. 산화 스트레스는 신경퇴행성 질환 환자의 뇌에서 자주 보이고 lipofuscin도 여러 신경퇴행성 질환과 관련이 있고 *PSAP* 변이는 리소좀 축적 질환과 파킨슨병에서 보고되었다. 그래서 이 취약성은 노화와 함께 신경퇴행이 일어나는 과정을 이해하는 단서가 될 수 있다.


# 사후 조직의 한계와 CRISPRbrain

앞에서 말했듯이 사후 조직으로는 유전자 기능 실험을 할 수 없고 마우스 모델은 인간 뇌의 특징을 재현하는 데 한계가 있다. 그래서 인간 iPSC 유래 뉴런과 오가노이드가 이 공백을 메우는 선택지가 된다. 인간 iPSC 유래 뉴런에 pooled 스크린을 결합하면 단백질을 만드는 거의 모든 유전자를 한 번에 교란하면서 각 유전자의 효과를 따로 읽을 수 있다. Tian et al. (2021)의 유전체 규모 스크린은 gRNA 빈도로 읽는 생존 스크린과 FACS로 나누어 읽는 표현형 스크린이었고 단일 세포 전사체까지 읽은 것은 고른 유전자였다. 연구진은 유전체 규모 스크린의 hit이면서 신경퇴행성 질환과 관련된 유전자 가운데 CRISPRi 184개와 CRISPRa 100개를 골라 유전자마다 gRNA 두 개로 CROP-seq를 했다. 또한 Tian et al. (2021)은 CRISPRbrain이라는 데이터 공개 플랫폼도 함께 만들었다. 여러 연구실이 서로 다른 인간 세포 유형에서 수행한 기능 유전체학 스크린 결과를 한곳에 모아 비교할 수 있게 한 이 플랫폼에서는 어떤 유전자가 어느 세포 유형에서 특이적으로 필요한지를 그래프로 탐색할 수 있다. 이 연구에서도 뉴런 생존에 필요한 유전자 가운데 많은 수가 줄기세포나 암세포의 생존에는 영향을 주지 않았다. 이런 세포 유형 특이성은 여러 세포에서 발현되는 유전자의 결함이 왜 신경계 질환만 일으키는지를 설명할 수 있다.

---

References

Adamson, B., Norman, T. M., Jost, M., Cho, M. Y., Nuñez, J. K., Chen, Y., Villalta, J. E., Gilbert, L. A., Horlbeck, M. A., Hein, M. Y., Pak, R. A., Gray, A. N., Gross, C. A., Dixit, A., Parnas, O., Regev, A., & Weissman, J. S. (2016). A multiplexed single-cell CRISPR screening platform enables systematic dissection of the unfolded protein response. *Cell*, 167(7), 1867-1882.e21. doi:10.1016/j.cell.2016.11.048

Datlinger, P., Rendeiro, A. F., Schmidl, C., Krausgruber, T., Traxler, P., Klughammer, J., Schuster, L. C., Kuchler, A., Alpar, D., & Bock, C. (2017). Pooled CRISPR screening with single-cell transcriptome readout. *Nature Methods*, 14(3), 297-301. doi:10.1038/nmeth.4177

De Rubeis, S., He, X., Goldberg, A. P., Poultney, C. S., Samocha, K., Cicek, A. E., ... & Buxbaum, J. D. (2014). Synaptic, transcriptional and chromatin genes disrupted in autism. *Nature*, 515(7526), 209-215. doi:10.1038/nature13772

Dixit, A., Parnas, O., Li, B., Chen, J., Fulco, C. P., Jerby-Arnon, L., Marjanovic, N. D., Dionne, D., Burks, T., Raychowdhury, R., Adamson, B., Norman, T. M., Lander, E. S., Weissman, J. S., Friedman, N., & Regev, A. (2016). Perturb-Seq: Dissecting molecular circuits with scalable single-cell RNA profiling of pooled genetic screens. *Cell*, 167(7), 1853-1866.e17. doi:10.1016/j.cell.2016.11.038

Gilbert, L. A., Larson, M. H., Morsut, L., Liu, Z., Brar, G. A., Torres, S. E., Stern-Ginossar, N., Brandman, O., Whitehead, E. H., Doudna, J. A., Lim, W. A., Weissman, J. S., & Qi, L. S. (2013). CRISPR-mediated modular RNA-guided regulation of transcription in eukaryotes. *Cell*, 154(2), 442-451. doi:10.1016/j.cell.2013.06.044

Gilbert, L. A., Horlbeck, M. A., Adamson, B., Villalta, J. E., Chen, Y., Whitehead, E. H., Guimaraes, C., Panning, B., Ploegh, H. L., Bassik, M. C., Qi, L. S., Kampmann, M., & Weissman, J. S. (2014). Genome-scale CRISPR-mediated control of gene repression and activation. *Cell*, 159(3), 647-661. doi:10.1016/j.cell.2014.09.029

Jaitin, D. A., Weiner, A., Yofe, I., Lara-Astiaso, D., Keren-Shaul, H., David, E., Salame, T. M., Tanay, A., van Oudenaarden, A., & Amit, I. (2016). Dissecting immune circuits by linking CRISPR-pooled screens with single-cell RNA-seq. *Cell*, 167(7), 1883-1896.e15. doi:10.1016/j.cell.2016.11.039

Satterstrom, F. K., Kosmicki, J. A., Wang, J., Breen, M. S., De Rubeis, S., An, J.-Y., ... & Buxbaum, J. D. (2020). Large-scale exome sequencing study implicates both developmental and functional changes in the neurobiology of autism. *Cell*, 180(3), 568-584.e23. doi:10.1016/j.cell.2019.12.036

Tian, R., Gachechiladze, M. A., Ludwig, C. H., Laurie, M. T., Hong, J. Y., Nathaniel, D., Prabhu, A. V., Fernandopulle, M. S., Patel, R., Abshari, M., Ward, M. E., & Kampmann, M. (2019). CRISPR interference-based platform for multimodal genetic screens in human iPSC-derived neurons. *Neuron*, 104(2), 239-255.e12. doi:10.1016/j.neuron.2019.07.014

Tian, R., Abarientos, A., Hong, J., Hashemi, S. H., Yan, R., Dräger, N., Leng, K., Nalls, M. A., Singleton, A. B., Xu, K., Faghri, F., & Kampmann, M. (2021). Genome-wide CRISPRi/a screens in human neurons link lysosomal failure to ferroptosis. *Nature Neuroscience*, 24(7), 1020-1034. doi:10.1038/s41593-021-00862-0

Zhang, Y., Pak, C., Han, Y., Ahlenius, H., Zhang, Z., Chanda, S., Marro, S., Patzke, C., Acuna, C., Covy, J., Xu, W., Yang, N., Danko, T., Chen, L., Wernig, M., & Südhof, T. C. (2013). Rapid single-step induction of functional neurons from human pluripotent stem cells. *Neuron*, 78(5), 785-798. doi:10.1016/j.neuron.2013.05.029


---

> **주요 용어 안내**
>
> **Perturb-seq**: Pooled CRISPR 스크린과 단일 세포 RNA 시퀀싱을 결합한 기술. 여러 유전자를 한꺼번에 교란하고 각 세포가 받은 교란과 그 세포의 전사체를 함께 읽는다.
>
> **CRISPRi(CRISPR interference)**: DNA를 자르지 않고 절단 활성이 없는 Cas9(dCas9)에 붙인 KRAB 억제 도메인으로 전사를 억제하는 CRISPR 방법. DNA를 자를 때처럼 세포마다 다른 indel을 남기지 않아 pooled 스크린과 Perturb-seq에 쓰인다.
>
> **Ferroptosis**: 철에 의존하는 지질 과산화로 일어나는, apoptosis가 아닌 세포 사멸. 배양한 iPSC 유래 뉴런에서는 *PSAP*를 잃어 lysosome에 lipofuscin과 철이 쌓인 뒤 항산화제가 없을 때 일어났다.
