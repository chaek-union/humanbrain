# Chapter 24. Transposable element와 뇌 진화

22장에서 우리는 인간 뇌가 다른 영장류와 어떻게 달라졌는지를 살펴봤다. 인간 뇌는 다른 영장류와 같은 세포 유형을 갖지만 유전자 발현이 다르고 neocortex(신피질)가 더 크다. 그런데 이 차이를 만들어낸 원인은 무엇인가? 인간과 침팬지가 갈라진 뒤 두 유전체에는 약 3,500만 개의 단일 염기 변화와 약 500만 개의 indel이 쌓였다(Chimpanzee Sequencing and Analysis Consortium 2005). 두 종의 단백질 코딩 유전자에서 일어난 변화는 대부분 중립이거나 약간 해로운 allele이 고정된 것이었다. 두 종의 형태 차이를 만든 변화는 대부분 유전자를 언제, 어디서, 얼마나 켜고 끄는지를 정하는 cis-regulatory element(시스 조절 요소, CRE)에서 일어났을 것으로 추정되어 왔다(Agoglia et al. 2021). 새 CRE가 생기는 길 가운데 하나가 transposable element(전이인자, TE)다. 한때 "쓰레기 DNA(junk DNA)"로 불렸던 이 서열들이 뇌의 진화에 어떻게 쓰였는지를 이 장에서 다룬다.


# 유전체 안의 기생자

우리 유전체의 대부분은 단백질을 만드는 데 쓰이지 않는다. 약 20,000개의 단백질 코딩 유전자에서 단백질을 만드는 서열이 차지하는 공간은 전체 유전체의 1.5%에 불과하다(Cordaux & Batzer 2009). 나머지 98.5% 가운데 상당 부분이 TE다. TE란 유전체 안에서 다른 위치로 옮겨 갈 수 있는 DNA 서열이다. DNA transposon은 자신을 잘라 내어 새 자리에 붙인다. Retrotransposon은 RNA를 거쳐 만든 사본을 새 자리에 넣는다(Cordaux & Batzer 2009)(그림 24-1c). 문서 편집기에서 텍스트를 복사해 여기저기에 붙여넣는 것처럼 retrotransposon은 자기 사본을 유전체 곳곳에 퍼뜨린다. LINE 같은 autonomous element(자율적 요소)는 자신을 복사하는 단백질을 만드는 지침을 스스로 담고 있다. 그래서 TE는 "이기적 DNA(selfish DNA)"나 "유전체의 기생자"라고도 불린다(Orgel & Crick 1980; Doolittle & Sapienza 1980). 유전체 안에서 살아남는 것 말고는 phenotype(표현형)에 드러나는 기능이 없는 서열로 보았기 때문이다.

TE에는 여러 종류가 있다. LINE(Long Interspersed Nuclear Element)의 온전한 사본은 약 6,000 염기쌍 길이이며 자기 자신을 복사하는 데 필요한 효소를 스스로 코딩한다. 유전체에 있는 LINE-1(L1) 사본은 대부분 5′ 쪽이 잘리거나 내부가 재배열되거나 mutation이 쌓여 더는 움직이지 못한다(Cordaux & Batzer 2009). SINE(Short Interspersed Nuclear Element)은 길이가 짧은 TE로 LINE이 만든 효소를 빌려서 복사된다(그림 24-1a). 이 효소는 새 자리의 DNA 한 가닥을 자르고 잘린 끝에서 시작해 TE의 RNA를 DNA로 옮겨 적는다(Cordaux & Batzer 2009)(그림 24-1b). LINE을 자동차에 비유하면 SINE은 그 차를 얻어 타고 유전체 곳곳으로 퍼지는 히치하이커다. 인간 유전체에서 사본이 가장 많은 SINE은 Alu element(Alu 원소)다. Alu는 약 300 염기쌍 길이의 작은 서열인데 인간 유전체에 110만 개 이상의 사본이 있다. 이 사본을 모두 합치면 유전체 전체의 약 10%를 차지하며 단백질 코딩 서열이 차지하는 1.5%의 6배가 넘는다. 이토록 많은 공간을 차지하면서 단백질을 만들지 않는 Alu는 오랫동안 아무 기능이 없는 "쓰레기 DNA"로 여겨졌다. Alu가 유전자 조절에 쓰이는 사례가 쌓이면서 이 관점은 바뀌었다(Larsen et al. 2018).

![그림 24-1. LINE-1과 Alu가 자기 사본을 만드는 과정](../assets/figures/chapter24_figure1.png)

**그림 24-1. LINE-1과 Alu가 자기 사본을 만드는 과정.** (a) 세포 하나에서 일어나는 retrotransposition. ① 핵에서 RNA polymerase II가 온전한 L1(약 6,000 염기쌍)을, RNA polymerase III가 Alu(약 300 염기쌍)를 전사한다. RNA polymerase II가 만든 L1 RNA에는 5′ cap(흰 원)이 있고 RNA polymerase III가 만든 Alu RNA에는 없다. ② 두 RNA가 세포질로 나간다. ③ Ribosome(회색)이 L1 RNA에서 RNA에 붙는 ORF1 단백질(ORF1p, 노랑)과 DNA를 자르고 RNA를 DNA로 옮겨 적는 ORF2 단백질(ORF2p, 초록)을 만든다. 두 단백질은 주로 자기를 만든 L1 RNA에 붙어 ribonucleoprotein(리보핵단백질, RNP)이 된다. Alu RNA는 SRP9/14(연보라)와 결합한 채 ribosome 근처에서 ORF2p를 얻는다고 제안되었다(점선). 이 만남이 세포질과 핵 가운데 어디에서 일어나는지는 아직 모른다. ④ RNP가 핵으로 돌아가는 경로는 잘 알려지지 않았다. ⑤ 새 자리에 사본이 들어간다. 점선 상자 안의 과정을 (b)에 확대했다. (b) ORF2p가 새 자리의 DNA 한 가닥을 TTTT와 AA 사이에서 자른다. 잘린 가닥의 3′ 끝에서 시작해 L1 RNA(연한 주황)를 주형으로 새 DNA(진한 주황)를 만든다. 둘째 가닥이 만들어지는 과정은 잘 알려지지 않았고 새 사본은 5′ 쪽이 없는 경우가 많다. Alu RNA도 같은 방식으로 들어가는 것으로 보인다. (c) DNA transposon은 transposase가 잘라 내어 새 자리에 붙이므로 원래 자리가 빈다. Retrotransposon은 RNA를 거친 사본을 새 자리에 넣으므로 원래 사본이 남는다. 요소와 분자의 크기는 실제 비율이 아니다. (Cordaux & Batzer 2009의 Box 1을 바탕으로 다시 그림)

<iframe src="../assets/animations/l1-tprt-truncation.html" title="LINE-1의 target-primed reverse transcription과 5′ 절단 누적" loading="lazy" style="display:block;width:100%;height:605px;margin:1.5em 0 1em;border:0">

![LINE-1의 target-primed reverse transcription과 5′ 절단 누적(모의 데이터)](../assets/animations/l1-tprt-truncation.png)

</iframe>

위 애니메이션은 인간 유전체의 온전한 LINE-1(L1, 약 6,000 염기쌍)이 target-primed reverse transcription(TPRT)으로 새 자리 12곳에 사본을 넣는 과정을 계산한 모의 데이터다. ORF2p가 새 자리 DNA 한 가닥의 5′-TTTT|AA-3′ 사이를 자르면 잘린 3′ 끝에 L1 RNA의 3′ poly(A) 꼬리가 반대 방향으로 짝을 이루고 그 끝에서 L1 RNA를 3′에서 5′ 쪽(3′ UTR, ORF2, ORF1, 5′ UTR)으로 거꾸로 읽으며 새 DNA를 5′에서 3′ 쪽으로 만든다. 합성이 5′ UTR에 닿기 전에 멈추면 3′ 쪽만 남고 내부 RNA polymerase II promoter가 없는 5′ 잘린 사본이 들어가 스스로 다시 전사되지 못한다. 원리를 보이기 위해 100 염기쌍마다 일정한 중단 확률(0.030)을 가정한 단순 모형으로 계산하면 새 자리 12곳 중 10곳이 5′ 잘린 사본으로, 2곳이 약 6,000 염기쌍의 온전한 사본으로 남는다. 실제 유전체에서도 대부분의 L1 사본은 5′ 쪽이 잘리거나 내부가 재배열되거나 mutation이 쌓여 더는 움직이지 못하며(Cordaux & Batzer 2009) 둘째 가닥이 합성되어 유전체에 통합되는 세부 경로는 아직 잘 알려지지 않았다.


# 인간, 침팬지, 보노보 lineage의 Alu 증가

Alu는 영장류에만 있는 SINE이다. 마우스나 개의 유전체에는 Alu가 없다. Alu는 약 6,500만 년 전 영장류 조상에서 처음 등장했고 이후 영장류 진화 과정에서 폭발적으로 증가했다(Cordaux & Batzer 2009). 대형 유인원의 유전체 83개를 비교하면 Alu의 retrotransposition(역전위) 속도는 lineage(계통)에 따라 최대 15배까지 달랐고 인간, 침팬지, 보노보에서 가장 높았다(Hormozdiari et al. 2013). 인간의 속도는 침팬지와 보노보보다 약 2.2배 높다고 추정된다(Larsen et al. 2018). 반대로 오랑우탄에서는 Alu가 거의 멈춰 있었다. 같은 방법으로 찾은 종 고유의 Alu는 인간이 약 5,000개, 침팬지가 약 2,300개인데 오랑우탄은 약 250개였다(Locke et al. 2011). Lineage마다 속도가 왜 이렇게 다른지는 아직 분명하지 않다. 오랑우탄에 대해서는 L1의 서열이 바뀌어 L1 단백질이 Alu RNA와 덜 결합하게 되었거나 APOBEC 계열 효소가 Alu를 억제했다는 설명이 제시되었다(Locke et al. 2011). 세포가 TE를 억제하는 힘도 종마다 다르다. 침팬지와 보노보의 induced pluripotent stem cell(유도만능줄기세포, iPSC)에는 L1을 억제하는 단백질 APOBEC3B와 PIWIL2가 인간 iPSC보다 적었고 L1이 더 자주 움직였다(Marchetto et al. 2013). 이 결과는 L1에 관한 것이어서 인간에서 Alu가 더 많이 늘어난 이유를 설명하지는 못한다. 인간과 침팬지가 갈라진 뒤에 들어온 Alu는 인간에게만 있다. 이 젊은 Alu가 유전자 근처에 들어가면 그 유전자의 발현 패턴을 바꿀 수 있어 인간 특이적인 유전자 조절 변화의 원료가 될 수 있다.


# TE의 exaptation과 CRE

기생자가 어떻게 스위치가 되는가? 유전자의 발현은 transcription(전사)이 시작되는 곳의 promoter(프로모터)와 떨어진 곳에서 발현을 높이는 enhancer(인핸서)가 함께 조절한다(8장의 그림 8-1). 전등의 스위치(promoter)와 밝기 조절기(enhancer)가 함께 작동하는 것과 비슷하다. TE가 이 스위치나 조절기 역할을 새로 만들어낼 수 있다. TE가 transcription factor(전사인자, TF) 결합 자리를 얼마나 제공했는지는 [SOX2](https://www.genecards.org/cgi-bin/carddisp.pl?gene=SOX2)와 *POU3F2*(단백질 이름 BRN2)의 결합 자리 분석에서 유전체 전체 규모로 드러났다(Nishihara & Komiya 2026). 연구진은 human embryonic stem cell(인간 배아줄기세포, hESC)이 neural progenitor cell(신경 전구세포, NPC)로 분화하는 동안 얻은 공개 ChIP-seq 자료를 다시 분석해 SOX2가 hESC와 NPC에서, BRN2가 NPC에서 유전체의 어디에 결합하는지를 찾았다. SOX2는 stem cell의 pluripotency(다능성)와 신경 발달 모두에 관여하는 TF이고 BRN2는 대뇌 피질 progenitor에서 특히 중요한 TF다. SOX2나 BRN2가 결합하는 TE 사본은 2만 개가 넘었다. SOX2 결합 자리 가운데 TE에서 온 서열은 hESC에서 27.4%, NPC에서 20.2%였다(그림 24-2b).

연구진이 60종의 척추동물 유전체를 비교해 TE에서 온 이 결합 자리가 언제 들어왔는지를 추정하자 두 차례의 파동이 드러났다(그림 24-2a). 여기서 "파동"이란 특정 TE가 퍼지면서 수천 개의 새로운 TF 결합 자리를 유전체에 뿌린 사건을 가리킨다. 첫 번째 파동은 eutherian(진수류, 태반류) 공통 조상에서 일어났다. 고대 SINE과 LINE 서열이 SOX2 결합 자리로 쓰이기 시작했는데 이런 변화가 exaptation(기존 서열이 새 기능을 얻는 일)의 예다. 신경 분화의 조절 체계는 이미 초기 eutherian에서 대부분 갖춰져 있었고 이 TE들은 그 체계를 넓히고 다시 배선하고 다듬었다. NPC에서 SOX2가 결합하는 TE의 약 58%가 이 고대 파동에서 유래한 것이었다. 두 번째 파동은 simian(진원류, 원숭이와 유인원) 공통 조상에서 일어났다. MER51A는 simian에만, MER49는 haplorhine(직비원류, simian과 안경원숭이)에만 있는 endogenous retrovirus(내인성 레트로바이러스, ERV) 계열이며 두 계열이 퍼지면서 각각 SOX2와 BRN2의 결합 자리를 유전체 곳곳에 늘렸다. NPC에서만 SOX2가 결합하는 TE 근처의 유전자 가운데 발현이 올라간 유전자들을 분석하니 neurogenesis(신경 생성)와 관련된 유전자가 많았다. TE에서 온 결합 자리는 양옆 서열보다 약간 더 보존되어 있어 약한 purifying selection(정화 선택)을 받은 것으로 해석되었다. 근처 유전자의 enrichment만으로 신경 발달에 유리한 TE만 자연선택으로 남았다고 단정할 수는 없다. TE가 유전체에 들어간 자리는 mutation의 하나이고 그 가운데 유용한 것이 자연선택을 거쳐 새로운 CRE로 정착할 수 있다. 두 파동은 eutherian과 simian의 공통 조상에서 일어났으므로 인간과 다른 영장류의 차이를 설명하는 근거는 되지 못한다. TE는 simian에서 뉴런을 만드는 cis-regulatory 체계를 다양하게 만들었을 수 있다(Nishihara & Komiya 2026).

![그림 24-2. SOX2와 BRN2의 결합 자리가 된 TE의 두 파동](../assets/figures/chapter24_figure2.png)

**그림 24-2. SOX2와 BRN2의 결합 자리가 된 TE의 두 파동.** (a) 포유류 일곱 종의 계통수. 사람 유전체에서 SOX2나 BRN2가 결합하는 TE의 상동 서열을 60종의 척추동물 유전체에서 찾고 그 서열을 가진 가장 먼 종과 사람의 공통 조상에서 TE가 들어왔다고 추정했다. 첫 번째 파동(갈색)은 eutherian 공통 조상에서, 두 번째 파동(보라)은 simian 공통 조상에서 일어났다. 비율은 SOX2가 결합하는 TE 가운데 각 공통 조상에서 들어온 것의 몫이다. 오른쪽 칸은 그 파동의 TE를 함께 갖는 종을 색으로 표시한 것이다. MER49는 그림에 없는 안경원숭이에도 있다. 일곱 종은 관계를 보이려고 고른 대표이고 가지 길이는 시간에 비례하지 않는다. (b) hESC와 NPC에서 SOX2 결합 자리 가운데 TE 안에 있는 몫(원 그래프의 짙은 회색). 아래는 NPC의 핵을 확대한 모식도다. SOX2는 첫 번째 파동의 고대 SINE과 LINE, 두 번째 파동의 MER51A에 붙고 BRN2는 MER49에 붙는다. TE 밖의 DNA에도 SOX2 결합 자리가 있다. 회색 원통은 nucleosome이다. (Nishihara & Komiya 2026의 Figure 1, Figure 2와 Figure 4를 바탕으로 다시 그림)


# 뇌에서 두드러지는 TE의 작용

TE는 모든 세포에서 유전체의 조절 체계를 바꾸지만 뇌에서는 네 가지 작용이 두드러진다. 첫째, L1은 체세포에서도 다시 움직여 유전체의 새 위치에 들어간다. 이 과정을 somatic retrotransposition(체세포 역전위)이라고 부른다. 대부분의 체세포에서 TE는 DNA methylation(메틸화)과 histone modification(히스톤 변형)으로 침묵되어 있다. 사람 태아의 뇌에서는 L1 5′ UTR의 methylation이 같은 태아의 피부보다 낮았고(Coufal et al. 2009) neurogenesis 동안 L1 promoter가 일시적으로 이 억제에서 풀린다는 설명이 제시되었다(Baillie et al. 2011). 사람 L1을 넣은 흰쥐(rat) hippocampus(해마) neural stem cell(신경 줄기세포) 유래 neuronal precursor 배양과 형질전환 마우스의 뇌에서 L1이 새 위치로 옮겨 갔다(Muotri et al. 2005). 사람 태아 뇌와 hESC에서 얻은 NPC 배양에서도 조작한 사람 L1이 새 위치로 옮겨 갔고 성인 사람 뇌의 hippocampus에는 같은 사람의 심장이나 간보다 L1 사본이 많았다(Coufal et al. 2009). L1이 움직일 때 Alu도 L1의 효소를 빌려 함께 움직인다. 세 사람의 hippocampus와 caudate nucleus(미상핵) 조직에서는 체세포 L1 insertion 후보 7,743개와 함께 Alu insertion 후보 13,692개가 찾아졌다(Baillie et al. 2011). 그 결과 같은 사람의 뇌에 있는 일부 뉴런이 서로 약간씩 다른 유전체를 갖게 되는데 이런 상태를 somatic mosaicism(체세포 모자이크 현상)이라 한다(그림 24-3).

L1이 움직이는 세포로는 분열하는 neuronal precursor와 NPC가 지목되었고 사람에서는 발달 중인 뇌에서 retrotransposition이 일어난다고 해석되었다(Muotri et al. 2005; Coufal et al. 2009; Evrony et al. 2016). 한 progenitor에 들어간 L1은 그 세포에서 나온 모든 자손이 물려받으므로 이른 시기의 insertion일수록 많은 뉴런이 함께 갖는다(그림 24-3a). 이런 mosaicism이 뉴런의 개별적인 정체성과 기능적 다양성에 기여할 수 있다는 가설이 제기되었다. 그러나 뉴런 하나에 들어간 체세포 L1의 수는 연구마다 크게 다르게 추정되었다. 대뇌 피질과 caudate nucleus의 단일 뉴런 300개를 시퀀싱한 결과로는 뉴런당 0.6개 미만이었고 대부분의 뉴런에는 검출되는 체세포 insertion이 없었다(Evrony et al. 2012). Hippocampus 뉴런의 단일 세포 분석에서는 뉴런당 13.7개라는 추정이 나왔다(Upton et al. 2015). 같은 자료를 다시 분석하면 세포당 약 0.2개로 약 50배 낮았다(Evrony et al. 2016). Prefrontal cortex(전전두 피질) 뉴런에서는 뉴런당 1.29개, 같은 사람의 뇌 밖 조직에서는 세포당 0.60개로 추정되어 체세포 L1 insertion은 뇌 밖에서도 일어난다(Zhao et al. 2019). 체세포 L1이 대뇌 피질과 caudate nucleus 뉴런의 다양성을 만드는 주된 원천은 아니라는 해석도 있어(Evrony et al. 2012) 이 가설은 아직 실험적으로 완전히 검증되지 않았다.

![그림 24-3. Neural progenitor의 체세포 L1 insertion과 뉴런의 somatic mosaicism](../assets/figures/chapter24_figure3.png)

**그림 24-3. Neural progenitor의 체세포 L1 insertion과 뉴런의 somatic mosaicism.** (a) 분열하는 neural progenitor(초록) 하나에서 뉴런(빨강) 16개가 나오는 lineage. 별은 L1 insertion이 생긴 세포이고 핵의 색은 그 세포가 가진 insertion이다. Insertion은 그 세포에서 나온 모든 자손에게 전달된다. 이른 시기의 insertion(보라)은 뉴런 8개가, 늦은 시기의 insertion(노랑)은 2개가 함께 갖는다. (b) 성인 대뇌 피질의 한 조각. 서로 다른 insertion을 가진 뉴런과 insertion이 없는 뉴런(흰색)이 섞여 있다. 세포의 수와 insertion의 시기, 비율은 가상의 예다. 실제로 뉴런 하나에 들어간 체세포 L1의 수는 연구마다 크게 다르게 추정되었다(본문).

둘째, Alu는 주로 신경계에서 발현되는 non-coding RNA(비코딩 RNA)의 원천이다. 가장 잘 알려진 것이 BC200이다. BC200은 Alu monomer(단량체)에서 유래한 약 200 뉴클레오타이드 길이의 non-coding RNA이며 RNA polymerase III가 전사한다(Martignetti & Brosius 1993). 이 RNA는 사람 조직 가운데 뇌의 RNA에서만 검출되었고 폐나 신장에서는 검출되지 않았다(Tiedge et al. 1993). BC200은 dendrite(수상돌기)가 많은 영역에 모여 있고(Tiedge et al. 1993) in vitro translation(시험관 번역) 실험에서 단백질 합성을 억제했다(Kondrashov et al. 2005)(그림 24-4a). Dendrite에서 일어나는 local protein synthesis(국소 단백질 합성)는 학습과 기억의 분자적 기반인 synaptic plasticity(시냅스 가소성)의 핵심 기전일 수 있다(Kondrashov et al. 2005). 셋째, Alu는 circular RNA(원형 RNA, circRNA)의 생성을 촉진한다. CircRNA는 끝과 끝이 붙어 고리를 이루는 RNA다. 한 exon(엑손)의 양옆 intron(인트론)에 서로 반대 방향으로 놓인 두 개의 Alu, 곧 inverted Alu repeat(역방향 Alu 반복)이 있으면 두 Alu의 RNA가 짝을 이뤄 떨어진 splice site(스플라이싱 자리)를 가깝게 모으고 그 exon의 끝이 자신의 시작에 이어지는 back-splicing이 일어난다(Lee et al. 2024)(그림 24-4b). 긴 종이 띠의 양 끝에 자석을 붙여두면 고리가 되는 것과 같다. 이 circRNA는 사람과 마우스의 뇌 조직과 시냅스에서 특히 풍부하게 발견되며 유전자 발현의 조절에 관여한다(Rybak-Wolf et al. 2015; You et al. 2015).

넷째, Alu는 A-to-I RNA editing(RNA 편집)의 주요 표적이다. ADAR이라는 효소는 double-stranded RNA(이중 가닥 RNA, dsRNA)에서 adenosine(A)을 inosine(I)으로 바꾼다. Inverted Alu repeat이 형성하는 dsRNA가 바로 ADAR의 주요 기질이다(Bazak et al. 2014). 사람 조직을 비교하면 전체 editing 수준은 골격근을 빼고는 조직 사이에 대체로 비슷했고 뇌 영역들은 editing 양상으로 다른 조직과 구분되었다(Tan et al. 2017). Inosine은 translation(번역)에서 G로 읽힌다. 문장 교정에 비유하면 RNA editing은 "a"를 "g"로 읽히게 바꾸는 자동 편집기다. Editing이 단백질 코딩 구간에서 일어나면 아미노산이 바뀔 수 있지만 Alu 안의 editing은 대부분 pre-mRNA의 intron과 3′ UTR에서 일어나 단백질 서열을 바꾸지 않는다(Larsen et al. 2018). 유전체 DNA는 그대로 두고 RNA만 바꾸는 editing은 RNA의 안정성이나 위치도 조절할 수 있다. 그래서 같은 유전자에서 만들어진 RNA가 editing 여부에 따라 서로 다른 기능을 지니게 된다. 사람 뇌의 전체 editing 수준은 영장류가 아닌 종보다 높으며 그 차이는 주로 영장류에만 있는 Alu 안의 editing에서 온다(Li et al. 2025). 이 관찰을 바탕으로 Alu의 확장이 뇌의 RNA 다양성을 늘려 인간의 인지 능력 진화에 기여했다는 가설이 제기되었다(Larsen et al. 2018).

![그림 24-4. Alu에서 온 RNA가 뉴런에서 하는 세 가지 일](../assets/figures/chapter24_figure4.png)

**그림 24-4. Alu에서 온 RNA가 뉴런에서 하는 세 가지 일.** (a) Dendrite의 BC200 RNA. BC200은 Alu와 비슷한 5′ 구역(파랑), A가 많은 가운데 구역(흰색), 고유한 3′ 구역(회색)으로 이루어진다. RNA polymerase III가 전사하므로 5′ cap이 없다. In vitro translation 실험에서 단백질 합성을 억제했다(점선 막대). (b) 핵에서 일어나는 back-splicing. Exon 2의 양옆 intron에 서로 반대 방향으로 놓인 두 Alu(화살표 모양이 Alu의 방향)의 RNA가 짝을 이루면 exon 2의 끝과 시작이 가까워지고 둘이 이어지면 circRNA가 된다. (c) 3′ UTR에 있는 inverted Alu repeat은 dsRNA를 이룬다. ADAR1이 이 dsRNA의 일부 A를 I로 바꾸면 MDA5(보라)가 덜 활성화된다. ADAR1이 모자라면(점선) 편집되지 않은 dsRNA를 따라 MDA5가 늘어서고 type I interferon(회색 점) 반응이 켜진다. 분자의 크기는 실제 비율이 아니다. (Lee et al. 2024의 Figure 2와 Figure 4를 바탕으로 다시 그림)


# Alu가 일으키는 질환

Alu가 유전자 안에 들어가면 그 유전자의 기능이 파괴될 수 있다. 유전자의 exon 사이에 들어간 Alu가 비정상적인 splicing(스플라이싱)을 일으키면 잘못된 단백질이 만들어질 수 있다(Payer et al. 2019). 인간 유전체에는 이런 Alu 사본이 110만 개 넘게 있다. Alu의 해로운 활성이 관여한다고 기록된 신경 및 신경퇴행 질환은 적어도 37개다(Larsen et al. 2018). 척수성 근위축증(spinal muscular atrophy)과 관련된 [*SMN1*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=SMN1)에서는 Alu가 exonization(엑손화), deletion(결실), circRNA 형성으로 유전자의 기능을 방해한다고 정리되었다(Larsen et al. 2018). 신경섬유종증 1형(neurofibromatosis type 1)에서는 [*NF1*](https://www.genecards.org/cgi-bin/carddisp.pl?gene=NF1) 유전자의 intron에 새로 들어간 Alu가 splicing 때 다음 exon을 빠뜨려 reading frame(읽기틀)을 바꾼 사례가 보고되었다(Wallace et al. 1991). 알츠하이머병 환자의 hippocampus에서는 A-to-I editing이 건강한 사람보다 줄어 있었다(Khermesh et al. 2016). 이 연구가 측정한 자리는 대부분 시냅스 유전자의 단백질 코딩 구간에 있으므로 Alu 안의 editing도 줄었는지는 이 결과로 알 수 없다.

세포 안에서 dsRNA가 발견되면 MDA5 같은 감지 단백질이 이 RNA를 바이러스 감염의 신호로 받아들여 type I interferon(제1형 인터페론) 반응을 일으킨다(Lee et al. 2024). Inverted Alu repeat이 만드는 dsRNA도 MDA5에 감지될 수 있다. ADAR1이 이 dsRNA를 편집하면 MDA5가 덜 활성화되어 면역 반응이 억제된다. ADAR1이 모자라면 편집되지 않은 inverted Alu repeat이 MDA5를 활성화한다(Lee et al. 2024)(그림 24-4c). 에카르디-구티에르 증후군(Aicardi-Goutières syndrome, AGS)은 영아기의 뇌병증과 뇌척수액의 type I interferon 활성 증가로 정의되는 뇌 염증성 질환이다. AGS는 *TREX1*, *RNASEH2A*, *RNASEH2B*, *RNASEH2C*, *SAMHD1*, *ADAR*, *IFIH1*, *LSM11*, *RNU7-1* 같은 여러 유전자의 변이로 생기며 *ADAR*은 ADAR1을, *IFIH1*은 MDA5를 만드는 유전자다(Goldbach-Mansky et al. 2025). 편집되지 않은 inverted Alu repeat이 MDA5를 활성화한다는 결과는 AGS 환자에게서 ADAR1 변이가 자주 발견되는 이유를 설명할 수 있다(Lee et al. 2024). 유전체에 뿌려진 110만 개가 넘는 Alu 사본 가운데 일부는 우연히 유전자 조절에 유용한 위치에 들어가 새로운 CRE로 정착했다. 다른 사본은 splicing을 바꾸거나 면역 반응을 일으켜 질환의 원인이 된다. 23장에서 다룬 "진화가 남긴 복잡성"이 Alu에서도 나타난다.

---

References

Agoglia, R. M., Sun, D., Birey, F., Yoon, S.-J., Miura, Y., Sabatini, K., Pașca, S. P., & Fraser, H. B. (2021). Primate cell fusion disentangles gene regulatory divergence in neurodevelopment. *Nature*, 592(7854), 421-427. doi:10.1038/s41586-021-03343-3

Baillie, J. K., Barnett, M. W., Upton, K. R., Gerhardt, D. J., Richmond, T. A., De Sapio, F., Brennan, P. M., Rizzu, P., Smith, S., Fell, M., Talbot, R. T., Gustincich, S., Freeman, T. C., Mattick, J. S., Hume, D. A., Heutink, P., Carninci, P., Jeddeloh, J. A., & Faulkner, G. J. (2011). Somatic retrotransposition alters the genetic landscape of the human brain. *Nature*, 479(7374), 534-537. doi:10.1038/nature10531

Bazak, L., Haviv, A., Barak, M., Jacob-Hirsch, J., Deng, P., Zhang, R., Isaacs, F. J., Rechavi, G., Li, J. B., Eisenberg, E., & Levanon, E. Y. (2014). A-to-I RNA editing occurs at over a hundred million genomic sites, located in a majority of human genes. *Genome Research*, 24(3), 365-376. doi:10.1101/gr.164749.113

Chimpanzee Sequencing and Analysis Consortium. (2005). Initial sequence of the chimpanzee genome and comparison with the human genome. *Nature*, 437(7055), 69-87. doi:10.1038/nature04072

Cordaux, R., & Batzer, M. A. (2009). The impact of retrotransposons on human genome evolution. *Nature Reviews Genetics*, 10(10), 691-703. doi:10.1038/nrg2640

Coufal, N. G., Garcia-Perez, J. L., Peng, G. E., Yeo, G. W., Mu, Y., Lovci, M. T., Morell, M., O'Shea, K. S., Moran, J. V., & Gage, F. H. (2009). L1 retrotransposition in human neural progenitor cells. *Nature*, 460(7259), 1127-1131. doi:10.1038/nature08248

Doolittle, W. F., & Sapienza, C. (1980). Selfish genes, the phenotype paradigm and genome evolution. *Nature*, 284(5757), 601-603. doi:10.1038/284601a0

Evrony, G. D., Cai, X., Lee, E., Hills, L. B., Elhosary, P. C., Lehmann, H. S., Parker, J. J., Atabay, K. D., Gilmore, E. C., Poduri, A., Park, P. J., & Walsh, C. A. (2012). Single-neuron sequencing analysis of L1 retrotransposition and somatic mutation in the human brain. *Cell*, 151(3), 483-496. doi:10.1016/j.cell.2012.09.035

Evrony, G. D., Lee, E., Park, P. J., & Walsh, C. A. (2016). Resolving rates of mutation in the brain using single-neuron genomics. *eLife*, 5, e12966. doi:10.7554/eLife.12966

Goldbach-Mansky, R., Alehashemi, S., & de Jesus, A. A. (2025). Emerging concepts and treatments in autoinflammatory interferonopathies and monogenic systemic lupus erythematosus. *Nature Reviews Rheumatology*, 21(1), 22-45. doi:10.1038/s41584-024-01184-8

Hormozdiari, F., Konkel, M. K., Prado-Martinez, J., Chiatante, G., Herraez, I. H., Walker, J. A., ... & Eichler, E. E. (2013). Rates and patterns of great ape retrotransposition. *Proceedings of the National Academy of Sciences*, 110(33), 13457-13462. doi:10.1073/pnas.1310914110

Khermesh, K., D'Erchia, A. M., Barak, M., Annese, A., Wachtel, C., Levanon, E. Y., Picardi, E., & Eisenberg, E. (2016). Reduced levels of protein recoding by A-to-I RNA editing in Alzheimer's disease. *RNA*, 22(2), 290-302. doi:10.1261/rna.054627.115

Kondrashov, A. V., Kiefmann, M., Ebnet, K., Khanam, T., Muddashetty, R. S., & Brosius, J. (2005). Inhibitory effect of naked neural BC1 RNA or BC200 RNA on eukaryotic in vitro translation systems is reversed by poly(A)-binding protein (PABP). *Journal of Molecular Biology*, 353(1), 88-103. doi:10.1016/j.jmb.2005.07.049

Larsen, P. A., Hunnicutt, K. E., Larsen, R. J., Yoder, A. D., & Saunders, A. M. (2018). Warning SINEs: Alu elements, evolution of the human brain, and the spectrum of neurological disease. *Chromosome Research*, 26(1-2), 93-111. doi:10.1007/s10577-018-9573-4

Lee, K., Ku, J., Ku, D., & Kim, Y. (2024). Inverted Alu repeats: friends or foes in the human transcriptome. *Experimental & Molecular Medicine*, 56(6), 1250-1262. doi:10.1038/s12276-024-01177-3

Li, C., Lv, W., He, Z., Pan, X., Zeng, Y., Mulder, J., Sjöstedt, E., Huang, Z., Liu, W., Xu, L., Eisenberg, E., Lin, L., Hansen, J. B., Huang, J., & Luo, Y. (2025). Landscape of A-I RNA editing in mouse, pig, macaque, and human brains. *Nucleic Acids Research*, 53(11), gkaf534. doi:10.1093/nar/gkaf534

Locke, D. P., Hillier, L. W., Warren, W. C., Worley, K. C., Nazareth, L. V., Muzny, D. M., ... & Wilson, R. K. (2011). Comparative and demographic analysis of orang-utan genomes. *Nature*, 469(7331), 529-533. doi:10.1038/nature09687

Marchetto, M. C. N., Narvaiza, I., Denli, A. M., Benner, C., Lazzarini, T. A., Nathanson, J. L., ... & Gage, F. H. (2013). Differential L1 regulation in pluripotent stem cells of humans and apes. *Nature*, 503(7477), 525-529. doi:10.1038/nature12686

Martignetti, J. A., & Brosius, J. (1993). BC200 RNA: a neural RNA polymerase III product encoded by a monomeric Alu element. *Proceedings of the National Academy of Sciences*, 90(24), 11563-11567. doi:10.1073/pnas.90.24.11563

Muotri, A. R., Chu, V. T., Marchetto, M. C. N., Deng, W., Moran, J. V., & Gage, F. H. (2005). Somatic mosaicism in neuronal precursor cells mediated by L1 retrotransposition. *Nature*, 435(7044), 903-910. doi:10.1038/nature03663

Nishihara, H., & Komiya, A. (2026). Transposable element-mediated evolutionary expansion of Sox2- and Brn2-binding regulatory modules for mammalian neural-cell differentiation. *Genome Biology*, 27, 114. doi:10.1186/s13059-026-04050-w

Orgel, L. E., & Crick, F. H. C. (1980). Selfish DNA: the ultimate parasite. *Nature*, 284(5757), 604-607. doi:10.1038/284604a0

Payer, L. M., Steranka, J. P., Ardeljan, D., Walker, J., Fitzgerald, K. C., Calabresi, P. A., Cooper, T. A., & Burns, K. H. (2019). Alu insertion variants alter mRNA splicing. *Nucleic Acids Research*, 47(1), 421-431. doi:10.1093/nar/gky1086

Rybak-Wolf, A., Stottmeister, C., Glažar, P., Jens, M., Pino, N., Giusti, S., Hanan, M., Behm, M., Bartok, O., Ashwal-Fluss, R., Herzog, M., Schreyer, L., Papavasileiou, P., Ivanov, A., Öhman, M., Refojo, D., Kadener, S., & Rajewsky, N. (2015). Circular RNAs in the mammalian brain are highly abundant, conserved, and dynamically expressed. *Molecular Cell*, 58(5), 870-885. doi:10.1016/j.molcel.2015.03.027

Tan, M. H., Li, Q., Shanmugam, R., Piskol, R., Kohler, J., Young, A. N., Liu, K. I., Zhang, R., Ramaswami, G., Ariyoshi, K., Gupte, A., Keegan, L. P., George, C. X., Ramu, A., Huang, N., Pollina, E. A., Leeman, D. S., Rustighi, A., Goh, Y. P. S., GTEx Consortium, Chawla, A., Del Sal, G., Peltz, G., Brunet, A., Conrad, D. F., Samuel, C. E., O'Connell, M. A., Walkley, C. R., Nishikura, K., & Li, J. B. (2017). Dynamic landscape and regulation of RNA editing in mammals. *Nature*, 550(7675), 249-254. doi:10.1038/nature24041

Tiedge, H., Chen, W., & Brosius, J. (1993). Primary structure, neural-specific expression, and dendritic location of human BC200 RNA. *The Journal of Neuroscience*, 13(6), 2382-2390. doi:10.1523/JNEUROSCI.13-06-02382.1993

Upton, K. R., Gerhardt, D. J., Jesuadian, J. S., Richardson, S. R., Sánchez-Luque, F. J., Bodea, G. O., Ewing, A. D., Salvador-Palomeque, C., van der Knaap, M. S., Brennan, P. M., Vanderver, A., & Faulkner, G. J. (2015). Ubiquitous L1 mosaicism in hippocampal neurons. *Cell*, 161(2), 228-239. doi:10.1016/j.cell.2015.03.026

Wallace, M. R., Andersen, L. B., Saulino, A. M., Gregory, P. E., Glover, T. W., & Collins, F. S. (1991). A de novo Alu insertion results in neurofibromatosis type 1. *Nature*, 353(6347), 864-866. doi:10.1038/353864a0

You, X., Vlatkovic, I., Babic, A., Will, T., Epstein, I., Tushev, G., Akbalik, G., Wang, M., Glock, C., Quedenau, C., Wang, X., Hou, J., Liu, H., Sun, W., Sambandan, S., Chen, T., Schuman, E. M., & Chen, W. (2015). Neural circular RNAs are derived from synaptic genes and regulated by development and plasticity. *Nature Neuroscience*, 18(4), 603-610. doi:10.1038/nn.3975

Zhao, B., Wu, Q., Ye, A. Y., Guo, J., Zheng, X., Yang, X., Yan, L., Liu, Q.-R., Hyde, T. M., Wei, L., & Huang, A. Y. (2019). Somatic LINE-1 retrotransposition in cortical neurons and non-brain tissues of Rett patients and healthy individuals. *PLOS Genetics*, 15(4), e1008043. doi:10.1371/journal.pgen.1008043


---

> **주요 용어 안내**
>
> **Transposable element(전이인자, TE)**: 유전체 안에서 다른 위치로 옮겨 갈 수 있는 DNA 서열. 인간 유전체의 약 45%를 차지하며 LINE과 SINE(Alu)이 대표적이다.
>
> **Exaptation**: 기존 서열이 원래와 다른 새 기능을 얻는 진화적 현상. TE가 CRE로 쓰이게 된 것이 대표적 사례로, 신경 분화 유전자 근처에 transcription factor 결합 자리를 제공한다.
>
> **Alu element(Alu 원소)**: 약 300 염기쌍 길이의 영장류 특이적 TE. 인간 유전체에 110만 개 이상 존재하며 circRNA 생성, A-to-I RNA editing, 새로운 CRE 형성에 관여한다.
>
> **Somatic retrotransposition(체세포 역전위)**: 체세포, 특히 발달 중인 뇌의 세포에서 TE가 다시 움직여 유전체의 새로운 위치로 들어가는 현상. 같은 사람의 뉴런 일부가 조금씩 다른 유전체를 갖게 되는 somatic mosaicism의 원인이 된다.
