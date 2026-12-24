# Chapter 25. 뇌 오가노이드의 탄생

2013년 오스트리아 빈의 분자생물공학연구소(IMBA)에서 Madeline Lancaster와 Juergen Knoblich는 배양 접시의 작은 구 모양 조직이 뉴런을 만들면서 뇌와 비슷한 구조를 이룬다는 결과를 Nature에 발표했다(Lancaster et al. 2013). 조직 안에는 ventricle(뇌실)처럼 생긴 공간이 있었고, 그 둘레에 progenitor(전구세포)가 늘어서 있었으며, 어린 뉴런이 바깥쪽으로 이주했다. Ventricle은 뇌척수액이 찬 뇌 안의 공간이고, 발달 중인 뇌에서는 그 둘레의 stem cell(줄기세포)이 뉴런을 만든다. 이 논문 뒤로 인간 뇌 발달을 배양 조직에서 실험하는 연구가 이어졌다. 그 전에는 인간 뇌 발달을 실험으로 따라가기 어려웠다. 연구를 위해 살아 있는 사람의 뇌에서 조직을 꺼낼 수는 없고, postmortem tissue(사후 조직)는 한 시점만 보여 주므로 발달 과정을 실시간으로 관찰할 수 없다. 마우스 뇌는 연구하기 편리하지만 인간의 뇌와 발달 기간과 세포 구성이 다르다. 피질에서 뉴런이 만들어지는 기간은 인간에서 약 4개월로 마우스의 10배쯤 되고, 시냅스가 만들어지고 다듬어지는 성숙은 출생 뒤에도 여러 해 동안 이어진다(Lindhout et al. 2024). 또 인간 피질의 outer subventricular zone(바깥쪽 뇌실하대, SZo)에는 outer radial glia(oRG, 바깥쪽 방사 글리아, [9장](../part3/chapter9.md))라는 progenitor가 많지만 마우스에는 이 세포가 극히 드물다. 인간 피질을 키우는 데 중요하다고 보는 세포가 마우스에 거의 없어서, 마우스 실험의 결과를 인간에게 그대로 적용하기 어려웠다.

Lancaster와 Knoblich는 인간 stem cell이 스스로 뇌 조직을 만들도록 두는 방법을 택했다. Human embryonic stem cell(인간 배아줄기세포, hESC)이나 induced pluripotent stem cell(유도만능줄기세포, iPSC)은 이론상 몸의 모든 세포로 분화할 수 있다. 두 사람은 이 세포를 3차원으로 배양하면서 발달에 필요한 최소한의 조건만 주면 세포 안의 발달 프로그램이 작동할 것이라고 가정했고, 이 가설을 시험한 프로토콜의 절차는 단순했다. 이렇게 만든 뇌 오가노이드(organoid)는 혈관, 감각 입력, 장거리 연결, 성숙한 회로, 면역 세포의 상당 부분이 빠져 있는 실험실 모델이다. 실제 인간 태아 뇌에서는 직접 조작하거나 반복해서 관찰하기 어려운 발달 과정을, 오가노이드에서는 인간 세포로 재현하고 perturbation(교란)을 주어 비교할 수 있다.

# Unguided 프로토콜과 self-organization

프로토콜은 네 단계로 이루어진다(그림 25-1a; Lancaster et al. 2013; Lancaster & Knoblich 2014). 첫째, hESC나 iPSC를 모아 embryoid body(배아체, EB)를 만든다. 2013년 논문은 웰 하나에 stem cell 4,500개를 넣었고(2014년 프로토콜은 9,000개), 이 3차원 덩어리는 초기 배아의 세포 집합을 어느 정도 모방한다. 평판에서 2차원으로 키우면 세포가 위아래로 층을 이룰 수 없으므로, 덩어리를 만드는 일이 뇌 조직을 키우는 첫 조건이다. 둘째, EB를 neural induction(신경 유도) 배지에서 키워 neuroectoderm(신경외배엽)이 생기게 한다. 이때 bone morphogenetic protein(뼈 형성 단백질, BMP)과 transforming growth factor β(TGF-β) 신호를 함께 막는 dual SMAD inhibition(이중 SMAD 억제)을 쓸 수도 있지만, Lancaster의 원래 프로토콜은 이 억제제를 넣지 않는다. 셋째, neuroectoderm이 생긴 EB를 Matrigel(마트리겔)에 묻는다. Matrigel은 젤리 같은 basement membrane(기저막) 단백질 혼합물로, 세포 둘레에서 extracellular matrix(세포외 기질, ECM)의 발판이 된다. 이 발판 안에서 조직이 3차원으로 부풀고, ventricle 비슷한 공간이 생기고, 세포의 안쪽 면과 바깥쪽 면이 구분되는 apicobasal polarity(정단-기저 극성)가 유지되었다(그림 25-1b). 넷째, Matrigel에 묻은 조직을 spinning bioreactor(회전 생물반응기, 배양액을 천천히 계속 저어 주는 용기)로 옮긴다. 배양액이 돌면 영양분과 산소가 조직에 더 잘 전달되어, 가만히 두고 키울 때 중심부에 생기는 necrosis(괴사)가 줄고 오가노이드가 더 크고 복잡하게 자란다(그림 25-1c).

![그림 25-1. Unguided 프로토콜의 네 단계](../assets/figures/chapter25_figure1.png)

**그림 25-1. Unguided 프로토콜의 네 단계.** (a) 위는 배양 날짜와 배지, 가운데는 배양 용기, 아래는 그 안의 조직을 확대한 단면이다. hPSC(hESC와 iPSC)를 낱개 세포로 떼어 U자 바닥 well에 모으면 EB가 된다. 6일째에 neural induction 배지로 옮기면 가장자리에 neuroectoderm(초록)이 생기고 안쪽에는 다른 세포(회색)가 남는다. 11일째에 Matrigel 방울에 묻으면 lumen(액체가 찬 공간)을 둘러싼 bud가 돋고, 15일째에 spinning bioreactor로 옮긴다. 약 30일 된 오가노이드에는 radial glia(초록)가 둘러싼 lumen과 그 바깥의 뉴런(빨강)이 여럿 있다. 시간 축의 간격은 실제 비율이 아니며, bFGF는 basic fibroblast growth factor다. (b) a에 네모로 표시한 bud의 벽. Neuroepithelial cell의 apical 면은 lumen을, basal 면은 Matrigel을 향하고, N-cadherin(검은 띠)은 apical 면에 모인다. (c) 가만히 둔 배양과 spinning bioreactor의 비교. 가만히 두면 중심부의 세포가 많이 죽고, 배양액을 돌리면 조직이 더 잘 살아남지만 중심부의 세포는 여전히 죽는다. 오가노이드의 크기와 죽은 세포의 수는 모식이다. 혈관이 없는 오가노이드의 크기 한계는 28장에서 다룬다. (Lancaster et al. 2013의 Figure 1과 Lancaster & Knoblich 2014의 Figure 1, 2를 바탕으로 다시 그림)

이 프로토콜에는 피질이나 thalamus(시상) 같은 영역을 지정하는 morphogen(형태형성인자, 세포에 어떤 세포가 될지 알려 주는 신호 물질)이 들어가지 않는다. Retinoic acid(레티노산, RA)는 생체에서 뒤쪽 정체성을 강하게 유도하는 신호이므로, 그 재료인 비타민 A도 초기 단계에는 빼고 후기 분화 배지에만 B27 보충제의 형태로 넣었다(Lancaster & Knoblich 2014). 그래서 이 방식을 unguided(비유도) 프로토콜이라고 부른다. 세포는 유전체에 담긴 발달 프로그램을 따르고 서로 신호를 주고받으면서 공간 패턴을 만들었다. 어떤 세포는 progenitor로 남아 계속 증식하고, 어떤 세포는 뉴런으로 분화해 이주하기 시작했다. 이렇게 외부의 지시 없이 세포가 구조를 이루는 일을 self-organization(자가 조직화)이라고 한다. 배양 8~10일이면 신경 정체성이 나타나고, 20~30일이면 뚜렷한 뇌 영역이 생겼다. 한 오가노이드에는 여러 영역이 섞여 있었고(그림 25-2a), 생기는 영역은 오가노이드마다 달랐다. 조사한 35개 모두에 dorsal cortex(등쪽 피질) 모양의 조직이 있었지만, choroid plexus(맥락얼기)는 25개, ventral forebrain(배쪽 전뇌)은 12개, retina(망막)는 4개에만 있었다(그림 25-2c; Lancaster et al. 2013).

피질을 닮은 영역에는 액체가 찬 ventricle 비슷한 공간이 생겼고, [PAX6](https://www.genecards.org/cgi-bin/carddisp.pl?gene=PAX6)와 SOX2를 발현하는 radial glia(방사 글리아)가 그 둘레에 줄지어 섰다(그림 25-2b). 이 층이 ventricular zone(뇌실대, VZ)에 해당한다. 그 바깥에는 TBR2([EOMES](https://www.genecards.org/cgi-bin/carddisp.pl?gene=EOMES))+ intermediate progenitor cell(중간 전구세포, IPC)이 자리 잡았는데, 이 배열은 subventricular zone(뇌실하대, SVZ)의 특징이다. 가장 바깥에는 [TBR1](https://www.genecards.org/cgi-bin/carddisp.pl?gene=TBR1)+ 어린 뉴런이 있었다. PAX6, TBR2, TBR1을 발현하는 세포가 안쪽부터 차례로 놓인 이 배열은 발달 초기의 인간 피질과 비슷했다. 다만 cortical plate(피질판, CP)의 층 구분은 생체만큼 뚜렷하지 않았다. Radial glia는 VZ 안에서 cell cycle(세포 주기)에 따라 핵이 오가는 interkinetic nuclear migration(INM, 9장)도 보였다.

![그림 25-2. 한 오가노이드 안의 여러 영역과 오가노이드 사이의 차이](../assets/figures/chapter25_figure2.png)

**그림 25-2. 한 오가노이드 안의 여러 영역과 오가노이드 사이의 차이.** (a) 여러 unguided 오가노이드에서 관찰된 영역을 한 단면에 모은 모식도. 피질을 닮은 엽에서는 radial glia(초록)가 lumen을 둘러싸고, IPC(노랑)와 뉴런(빨강)이 그 바깥에 있다. 색소가 있는 세포층(검정)은 retina, 연두색 바탕은 ventral forebrain, 회색 점은 그 밖의 세포다. (b) a에 네모로 표시한 벽의 확대. Lumen 쪽부터 VZ의 radial glia, SVZ의 IPC, 뉴런이 놓인다. oRG는 lumen 쪽 돌기 없이 바깥쪽으로 basal process만 뻗는다. 실제 오가노이드의 층 경계는 이 그림보다 흐리다. (c) 오가노이드 35개 가운데 각 영역이 있는 오가노이드의 비율. Dorsal cortex는 조직의 모양으로, ventral forebrain은 NKX2-1 염색으로, retina는 색소가 있는 상피로 판정했다(Lancaster et al. 2013). (d) Bioreactor 네 개에서 6개월 키운 오가노이드 19개의 세포 가운데 forebrain 클러스터에 든 세포의 비율. 막대 위의 숫자는 논문에 적힌 값이고, 1% 이상인 오가노이드는 6개다. Bioreactor 3의 오가노이드 네 개에 forebrain 세포가 몰려 있다. c와 d는 프로토콜, 배양 기간, 측정 방법이 서로 다르다. (a, b는 Lancaster et al. 2013의 Figure 1~4를 바탕으로, d는 Quadrato et al. 2017의 Extended Data Figure 3의 값으로 다시 그림)

<iframe src="../assets/animations/organoid-self-organization.html" title="인간 hPSC 뇌 오가노이드의 self-organization과 피질 유사 층 형성" loading="lazy" style="display:block;width:100%;height:578px;margin:1.5em 0 1em;border:0">

![인간 hPSC 뇌 오가노이드의 self-organization과 피질 유사 층 형성](../assets/animations/organoid-self-organization.png)

</iframe>

위 장면은 영역을 지정하는 외부 morphogen 없이 인간 hPSC(hESC와 iPSC)가 피질 유사 영역을 스스로 조직화하는 과정을 모의 데이터로 단순화해 보여 준다. 실제 unguided 오가노이드에는 피질 유사 엽 말고도 choroid plexus나 ventral forebrain, retina 같은 여러 영역이 섞여 생기지만(그림 25-2a, 25-2c) 이 장면은 EB 가장자리의 neuroectoderm에서 돋은 피질 유사 bud 하나를 확대해 따라간다. 바깥쪽 Matrigel이 ECM 발판으로 작용해 apicobasal polarity를 유지하고 bud 안쪽에 N-cadherin이 모인 lumen(apical)이 열리며 이 극성 축을 따라 VZ의 PAX6+ SOX2+ radial glia가 분열해 바깥 SVZ의 TBR2+ IPC와 SOX2+ oRG, 가장 바깥쪽의 TBR1+ 어린 뉴런을 차례로 만든다(Lancaster et al. 2013; Lancaster & Knoblich 2014). 점선 고리는 VZ의 radial glia 한 개가 lumen 표면에서 분열해 SVZ의 TBR2+ IPC를 만들고 그 IPC가 다시 분열해 TBR1+ 뉴런 두 개가 되어 바깥쪽까지 이주하는 한 계보의 경로를 표시한다. 오른쪽(좁은 화면에서는 아래) 분포 곡선은 화면에 놓인 모의 세포의 방사 위치에서 구한 상대 밀도이며 층의 공간 순서를 보여 주기 위한 모식 값이다. 뒤의 단일 세포 분석에서 보듯 실제 오가노이드에서는 neural progenitor 가운데 basal progenitor 비율이 6%로 태아 피질(34%)보다 낮았고(Camp et al. 2015) 바깥쪽 뉴런 층의 경계도 생체 cortical plate만큼 뚜렷하지 않았다(Lancaster et al. 2013).

# Outer radial glia의 재현

Radial glia는 ventricular radial glia(vRG), truncated radial glia(tRG), outer radial glia(oRG)로 나뉜다(세포 모양은 9장, 층은 그림 3-3). VZ에서 ventricle 표면에 붙어 분열하는 세포가 vRG이고, 인간에서는 임신 17주(GW17) 무렵부터 vRG의 돌기가 pia(연막)에 닿지 않고 SZo에서 끝나는 tRG가 된다(Nowakowski et al. 2016). 영장류 피질에 많고 페럿처럼 뇌에 주름이 있는 동물에도 있는 세 번째 유형이 oRG다(Hansen et al. 2010; Bilgic et al. 2023). oRG는 SZo에 자리를 잡고, basal process(기저 돌기)라는 긴 돌기를 피질 바깥쪽으로 뻗은 채 asymmetric division(비대칭 분열)으로 뉴런을 만들어낸다. 이 분열에서는 세포가 둘로 나뉠 때 하나는 계속 stem cell로 남고 다른 하나는 뉴런 쪽으로 분화하므로, stem cell 하나가 뉴런을 오랫동안 만들 수 있다. 인간 피질이 커지고 복잡해진 데에는 oRG가 뉴런을 많이 만드는 일이 중요했을 것으로 본다(Hansen et al. 2010). 마우스 뇌에는 이 세포가 극히 드물어서 마우스 실험으로는 이 기전을 연구하기 어려웠다. Lancaster의 오가노이드에는 ventricle 비슷한 공간의 표면에서 떨어진 SOX2+ progenitor가 꽤 많았고, 이 세포는 basal process만 있고 대부분 세로로 분열했다(그림 25-2b). 마우스 stem cell로 만든 오가노이드에서는 이런 세포가 드물게만 보였다. 이 결과로 oRG처럼 마우스에서 연구하기 어려운 세포를 인간 오가노이드에서 직접 연구할 수 있게 되었다.

# 오가노이드와 태아 피질의 비교

오가노이드의 모양이 뇌와 비슷해도 세포 안에서 발현되는 유전자까지 태아 뇌와 같은지는 따로 확인해야 한다. 2년 뒤 J. Gray Camp와 동료들은 단일 세포 RNA 시퀀싱(single-cell RNA sequencing, scRNA-seq)으로 이를 비교했다(Camp et al. 2015). 이 기술은 세포마다 발현된 유전자를 읽으며, 수백 개의 세포를 한꺼번에 분석해 각 세포의 유형을 가려낸다. 수정 후 12~13주(PCW) 태아의 neocortex(신피질)에서 226개, hESC와 iPSC로 만든 뇌 오가노이드에서 508개의 단일 세포를 시퀀싱했다. 오가노이드의 피질 유사 영역은 [FOXG1](https://www.genecards.org/cgi-bin/carddisp.pl?gene=FOXG1), [NFIA](https://www.genecards.org/cgi-bin/carddisp.pl?gene=NFIA), NFIB, [NEUROD6](https://www.genecards.org/cgi-bin/carddisp.pl?gene=NEUROD6) 같은 forebrain 피질의 마커(특정 세포 유형에서 발현되는 유전자)를 발현했고, 태아 피질의 세포 상태인 apical progenitor, basal progenitor, 초기 뉴런, 성숙 뉴런에 해당하는 클러스터를 이루었다. 태아 피질 발달에 관여하는 유전자 무리별로 보면, ECM 유전자는 18개 중 16개(89%), Notch/Delta 신호 유전자는 10개 중 7개(70%), neurite outgrowth(신경돌기 성장) 유전자는 25개 중 24개(96%)가 오가노이드에서도 태아 조직과 비슷한 발현 양상을 보였다. Neocortex의 질환이나 진화와 관련된 유전자도 80% 이상이 오가노이드의 피질 유사 세포에서 태아 조직과 비슷하게 발현되었다. 차이점도 있었다. Neural progenitor 가운데 basal progenitor(기저 전구세포)의 비율이 오가노이드에서 6%, 태아 조직에서 34%여서, SVZ에 자리하는 progenitor가 생체보다 적게 만들어졌다. 일부 오가노이드 클러스터는 ventral forebrain이나 피질이 아닌 영역의 특성을 보였고, 한 오가노이드 안에서도 영역 정체성이 뒤섞여 있었다. FOS와 [EGR1](https://www.genecards.org/cgi-bin/carddisp.pl?gene=EGR1) 같은 immediate early gene(IEG, 즉각 초기 유전자, 자극을 받으면 빠르게 발현되는 유전자)도 오가노이드에서 더 높게 발현되었다. IEG는 조직을 낱개의 세포로 떼어내는 과정에서도 발현되므로(van den Brink et al. 2017), 이 차이가 배양 환경 때문인지 세포를 준비한 방법 때문인지는 이 자료만으로 가르기 어렵다. 오가노이드와 태아 뇌를 더 자세히 비교한 연구는 27장에서 다룬다.

# Morphogen의 축과 dual SMAD inhibition

오가노이드 프로토콜의 배지와 억제제는 배아에서 neural tube(신경관)의 영역이 나뉘는 방식을 바탕으로 정한다. Neural tube는 발달 초기에 두 축을 따라 나뉜다. Anteroposterior axis(앞뒤 축, AP axis)를 따라 forebrain(전뇌)부터 척수까지의 영역이 정해지고(그림 25-3a), dorsoventral axis(등배 축, DV axis)를 따라 dorsal(등쪽)과 ventral(배쪽)에 서로 다른 뉴런이 생긴다(그림 25-3b). 예를 들어 척수의 motor neuron(운동뉴런)은 ventral progenitor에서 나온다. 두 축의 신호는 서로 영향을 주기도 해서, ventral 신호인 SHH가 앞뒤 축의 WNT 기울기를 만드는 WNT 길항제 DKK1을 유도한다(Cederquist et al. 2019). 앞뒤 축을 따른 영역 정체성은 WNT, RA, FGF 신호의 농도 기울기로 결정된다. 세 신호는 모두 뒤쪽에서 높고 앞쪽으로 갈수록 낮아지며 함께 뒤쪽 정체성을 유도하므로, 세 신호가 낮은 앞쪽 끝이 forebrain이 된다(Xue et al. 2024). FGF의 작용은 맥락에 따라 다르다. 마우스에서는 anterior neural ridge(앞쪽 신경 능선)에서 분비되는 FGF8이 telencephalon(종뇌)의 앞쪽 정체성을 돕고, 인간 오가노이드에 FGF8을 정해진 시점에 짧게 주면 telencephalon이 되는 세포가 늘었다(Sanchís-Calleja et al. 2026). WNT 신호가 커질수록 세포는 midbrain(중뇌), hindbrain(후뇌), 척수 쪽으로 결정되고, hindbrain과 척수 안에서 RA와 FGF8은 각각 앞쪽과 뒤쪽 HOX 유전자의 발현에 주로 영향을 준다(Xue et al. 2024). 그래서 dorsal forebrain 오가노이드 프로토콜은 처음 18일 동안 WNT 억제제를 넣는다(Velasco et al. 2019). 등배 축은 dorsal의 BMP와 WNT, ventral의 SHH가 맞서는 방식으로 제어된다(Xue et al. 2024). Dorsal의 높은 BMP 신호는 dorsal neural tube의 정체성을 유도하며, dorsal forebrain에서는 피질 excitatory neuron(흥분성 뉴런)을 만드는 progenitor가 생긴다. 반대쪽의 높은 SHH 신호는 interneuron이 생기는 ganglionic eminence(신경절융기)를 비롯한 ventral forebrain을 유도한다(Cederquist et al. 2019). 외부에서 SHH를 넣지 않으면 neuroectoderm 세포는 앞쪽 dorsal forebrain, 곧 neocortex의 정체성을 띠므로(Cederquist et al. 2019), dorsal cortex를 만드는 프로토콜은 SHH를 넣지 않는다.

SMAD는 BMP 신호와 TGF-β 신호를 receptor(수용체)에서 핵으로 전달하는 단백질 무리다. 개구리 배아의 ectoderm(외배엽)에서 BMP4는 epidermis(표피)를 유도하고 신경 운명을 억제하며, TGF-β와 같은 무리에 드는 activin은 mesoderm(중배엽)을 유도한다(Wilson & Hemmati-Brivanlou 1995). 두 갈래의 전달을 동시에 막는 것이 dual SMAD inhibition이고, 이렇게 처리한 stem cell은 neural lineage(신경 계통)로 분화한다(그림 25-3c). 처음 보고된 방법에서는 BMP 억제 단백질 Noggin과 TGF-β 신호 억제제 SB431542를 함께 처리하자 부착 배양한 hESC의 80% 이상이 빠르게 neural lineage의 세포로 바뀌었다(Chambers et al. 2009). 이후 저분자 BMP 억제제 LDN193189가 Noggin을 대신할 수 있게 되어(Chambers et al. 2012), 실험실에서는 SB431542(TGF-β receptor 억제제, ALK4/5/7 차단)와 LDN193189(BMP receptor 억제제, ALK2/3 차단)를 함께 쓴다. 두 화합물을 동시에 처리하면 세포가 mesoderm이나 endoderm(내배엽)으로 분화하는 길이 막히고, 앞쪽 neuroectoderm, 곧 forebrain 쪽으로 분화한다(Pașca 2018). 영역을 지정하는 신호를 따로 넣지 않아도 pluripotent stem cell(만능줄기세포, PSC)은 FOXG1과 PAX6를 발현하는 forebrain neuroectoderm 세포로 바뀌며(Chambers et al. 2012), 여기에 초기의 짧은 WNT 신호 억제를 더하면 피질이 아닌 운명이 억제되고 피질 정체성이 더 뚜렷해진다(Rosebrock et al. 2022). 그래서 여러 guided(유도) 프로토콜이 dual SMAD inhibition이나 SB431542로 neural induction을 시작한다(Velasco et al. 2019; Cederquist et al. 2019). Lancaster의 unguided 프로토콜은 배지의 조성으로 EB를 neural lineage로 이끈다. 이 프로토콜의 neural induction 배지는 endoderm과 mesoderm의 성장을 받쳐 주지 않는 최소 배지여서 neuroectoderm만 자란다(Lancaster & Knoblich 2014). 신호를 직접 막지 않는 만큼 결과가 고르지 않아서, unguided 오가노이드에서 극성을 띤 neuroectoderm이 생기는 비율은 배치마다 30~100%로 달랐다(Lancaster et al. 2017). Guided 프로토콜은 결과가 더 고르고 unguided 프로토콜은 세포가 스스로 분화할 여지가 더 크므로, 연구 질문에 따라 알맞은 방식이 다르다(Pașca 2018).

![그림 25-3. Neural tube의 두 축과 dual SMAD inhibition](../assets/figures/chapter25_figure3.png)

**그림 25-3. Neural tube의 두 축과 dual SMAD inhibition.** (a) 곧게 펴서 그린 neural tube. WNT, RA, FGF 신호는 뒤쪽으로 갈수록 강하고(쐐기의 두께), 세 신호가 약한 앞쪽 끝이 forebrain이 된다. 쐐기의 모양은 모식이다. 세 신호 가운데 뒤쪽 영역을 만드는 데 가장 중요한 것은 WNT였다(Xue et al. 2024). 앞쪽 끝에서 따로 분비되는 FGF8은 그리지 않았다. (b) 발달 초기 telencephalon의 관상 단면. Dorsal 정중선(황토색)에서 BMP와 WNT가, ventral 정중선(진녹색)에서 SHH가 나와 서로 맞선다. Dorsal 벽의 progenitor는 PAX6를, lateral ganglionic eminence(LGE)는 GSX2를, medial ganglionic eminence(MGE)는 NKX2-1을 발현한다. WNT는 두 축에서 모두 쓰이는 신호이고, a와 b의 색은 축을 구분한다. (c) 왼쪽은 개구리 배아의 ectoderm이다. BMP4 신호는 epidermis를, activin 신호는 mesoderm을 유도한다. 오른쪽은 hPSC다. LDN193189는 BMP receptor를, SB431542는 activin과 TGF-β의 receptor를 세포 안쪽에서 막아 SMAD가 활성화되지 않고(점선), 세포는 PAX6를 발현하는 neuroectoderm이 된다. 화살표는 활성화나 분화, 끝이 막힌 선은 억제를 뜻한다. (개념 도식. Xue et al. 2024, Cederquist et al. 2019, Wilson & Hemmati-Brivanlou 1995, Chambers et al. 2009, 2012를 바탕으로 그림)

# 태아 뇌 조직에서 키운 오가노이드

오가노이드는 인간 태아 뇌 조직에서 바로 키울 수도 있다(Hendriks et al. 2024). 이렇게 만든 것을 fetal brain organoid(태아 뇌 오가노이드, FeBO)라고 한다. Lancaster와 Knoblich의 출발점은 PSC인 hESC와 iPSC이고, FeBO의 출발점은 임신 12~15주(GW12~15)의 태아 뇌 조직이다(그림 25-4a). 1~2mm 크기의 조직 조각을 EGF, FGF-2, FGF-10이 든 무혈청 배지에 넣고 orbital shaker(배양 접시를 수평으로 원을 그리며 흔드는 장치)에서 배양하면, 조각이 스스로 커져 오가노이드가 된다. 확장 배양에는 Matrigel을 넣지 않으며, 조직이 ECM을 스스로 만든다. FeBO의 수립 효율은 95%를 넘었고, 8개월 동안 계대해 얻을 수 있는 조직의 양은 처음의 약 15,000배로 추정되었다. 오가노이드를 잘라서 계대하면 각 조각이 다시 온전한 오가노이드로 자랐다. FeBO에는 iPSC 유래 오가노이드가 재현하기 어렵다고 알려진 특성이 처음부터 있었다. 배양 중인 FeBO에서는 HOPX+ 세포의 두터운 층이 보였고, 단일 세포 분석에서 [HOPX](https://www.genecards.org/cgi-bin/carddisp.pl?gene=HOPX), [PTPRZ1](https://www.genecards.org/cgi-bin/carddisp.pl?gene=PTPRZ1), [FAM107A](https://www.genecards.org/cgi-bin/carddisp.pl?gene=FAM107A), PTN을 발현하는 oRG 집단이 확인되었다. [SOX2](https://www.genecards.org/cgi-bin/carddisp.pl?gene=SOX2)+ neural stem cell(신경 줄기세포)은 FeBO의 가장자리에, TUJ1+, DCX+, NeuN+ 뉴런은 안쪽에 자리 잡았다(그림 25-4b). 오래 확장 배양한 FeBO에서는 [SYN1](https://www.genecards.org/cgi-bin/carddisp.pl?gene=SYN1), PSD-95, [GRIN2A](https://www.genecards.org/cgi-bin/carddisp.pl?gene=GRIN2A), [GRIA1](https://www.genecards.org/cgi-bin/carddisp.pl?gene=GRIA1) 같은 시냅스 유전자와 oligodendrocyte(희소돌기세포) lineage 유전자 [PDGFRA](https://www.genecards.org/cgi-bin/carddisp.pl?gene=PDGFRA)의 RNA 발현이 늘었다. 성장인자를 빼고 0.5% basement membrane extract(기저막 추출물, Matrigel과 같은 종류의 재료)를 넣어 성숙을 유도하면 시냅스 구성 요소와 neurotransmitter(신경전달물질) receptor 유전자의 발현이 늘고, dorsal FeBO에서 CTIP2, [SATB2](https://www.genecards.org/cgi-bin/carddisp.pl?gene=SATB2) 같은 층별 마커가 질서 있게 나타났다. ECM 단백질의 proteome(단백질체)을 비교하면 FeBO의 ECM 구성은 PSC 유래 unguided 오가노이드와 cortical spheroid보다 실제 태아 뇌 조직에 훨씬 가까웠다.

FeBO는 떼어낸 자리의 영역 정체성도 유지했다. Dorsal forebrain에서 얻은 FeBO는 PAX6, [EMX1](https://www.genecards.org/cgi-bin/carddisp.pl?gene=EMX1), EMX2를 발현하며 피질 정체성을 유지했고, ventral forebrain에서 얻은 FeBO는 [NKX2-1](https://www.genecards.org/cgi-bin/carddisp.pl?gene=NKX2-1), [DLX2](https://www.genecards.org/cgi-bin/carddisp.pl?gene=DLX2), GSX2를 발현하며 ganglionic eminence 정체성을 유지했다. 이 정체성은 6개월 넘는 장기 배양에서도 대체로 안정적으로 유지되었다. 피질에서 얻은 FeBO line(계통)마다 primary visual cortex(일차 시각 피질, V1), prefrontal cortex(전전두 피질, PFC), temporal lobe(측두엽)와 parietal lobe(두정엽)의 마커가 각각 많이 발현되었다. CRISPR-Cas9로 [TP53](https://www.genecards.org/cgi-bin/carddisp.pl?gene=TP53), [PTEN](https://www.genecards.org/cgi-bin/carddisp.pl?gene=PTEN), NF1을 함께 결손시킨 FeBO line도 만들었는데, 이 조합은 glioblastoma(교모세포종) 모델에 흔히 쓰인다. FeBO와 iPSC 오가노이드는 서로 보완하는 도구다. 환자의 변이를 연구하거나 유전체를 편집할 때는 iPSC 오가노이드가 알맞고, 영역 정체성이 이미 정해진 인간 태아 뇌 세포의 특성을 볼 때는 FeBO가 알맞다.

![그림 25-4. Stem cell에서 만든 오가노이드와 FeBO](../assets/figures/chapter25_figure4.png)

**그림 25-4. Stem cell에서 만든 오가노이드와 FeBO.** (a) 두 오가노이드의 출발점. 위는 hPSC에서 EB를 거쳐 unguided 오가노이드를 만드는 길이다. 아래는 GW12~15 태아 뇌의 dorsal과 ventral telencephalon에서 얻은 1~2mm 조각을 orbital shaker에서 키우는 길이다. 조각이 어느 영역에서 왔는지는 마커 유전자의 발현으로 확인했다. 2~3주마다 잘라 계대하면 조각마다 다시 자라고, dorsal FeBO와 ventral FeBO는 각자 온 영역의 유전자를 계속 발현한다. Matrigel을 넣지 않는 것은 이 확장 배양 단계의 조건이다. (b) 두 오가노이드의 단면과 네모로 표시한 벽의 확대. Unguided 오가노이드에서는 SOX2+ radial glia가 안쪽 lumen을 둘러싸고 뉴런이 바깥에 있다. FeBO에서는 SOX2+ progenitor가 바깥 가장자리에, HOPX+ oRG가 그 안쪽에, 뉴런이 중심 쪽에 있다. 검은 띠는 apical 면에서 세포를 잇는 접합부다. (Hendriks et al. 2024의 Figure 1과 Lancaster et al. 2013의 Figure 1~3을 바탕으로 다시 그림)

# 장기 배양과 세포 다양성

오가노이드를 몇 달씩 배양하면 세포의 종류가 늘어난다. Giorgia Quadrato와 동료들은 Lancaster의 unguided 프로토콜을 고쳐, EB를 만드는 stem cell 수를 2,500개로 줄이고(2013년 논문은 4,500개), neural induction 조건을 다듬고, 마지막 분화 배지에 brain-derived neurotrophic factor(뇌 유래 신경영양인자, [BDNF](https://www.genecards.org/cgi-bin/carddisp.pl?gene=BDNF), 뉴런의 생존과 성장을 돕는 단백질)를 넣어 오가노이드를 9개월 넘게 키웠다(Quadrato et al. 2017). 그리고 3개월과 6개월 된 31개 오가노이드에서 82,291개의 단일 세포를 Drop-seq로 시퀀싱했다. 뇌 오가노이드 분야에서 당시까지 가장 규모가 큰 단일 세포 transcriptome(전사체) 분석이었다. 6개월 된 오가노이드의 세포는 10개의 주요 클러스터로 나뉘었고, 정체를 밝힌 7개에는 forebrain 피질 유사 세포와 뉴런, astrocyte(성상세포) 유사 세포([AQP4](https://www.genecards.org/cgi-bin/carddisp.pl?gene=AQP4), [GFAP](https://www.genecards.org/cgi-bin/carddisp.pl?gene=GFAP) 발현), oligodendrocyte precursor cell(OPC) 유사 세포를 포함한 progenitor, 증식 중인 progenitor, 도파민 뉴런 유사 세포(TH 발현), photoreceptor(광수용체 세포)를 포함한 retina 유사 세포(CRX, RCVRN 발현), 그리고 근육 유전자를 발현하는 mesoderm 유래 세포가 있었다. Astrocyte는 뇌 안에서 뉴런을 지지하는 별 모양의 세포이고, oligodendrocyte는 뉴런의 axon(축삭)을 감싸서 신호 전달을 빠르게 해 주는 세포다. 8개월 된 오가노이드에서는 dendritic spine(수상돌기 가시)이 전자현미경으로 관찰되었고, silicon probe(실리콘 탐침) 기록에서 7개 가운데 6개가 자발적 신경망 활동(spontaneous network activity)을 보였다(4개월 오가노이드에서는 4개 모두 보이지 않았다). Retina 유사 세포가 든 오가노이드에 빛을 비추자 일부 뉴런의 발화율이 줄었고, 시험한 오가노이드 10개 가운데 4개에서 이런 반응이 보였다.

오가노이드마다 세포 구성이 다르다는 문제도 드러났다. 다섯 클러스터는 89% 넘는 오가노이드에 있었지만, 도파민 뉴런 클러스터는 53%의 오가노이드에만, forebrain 클러스터는 32%의 오가노이드에만 나타났다(그림 25-2d). 같은 방법으로 만들어도 어떤 오가노이드에는 특정 세포 유형이 있고 다른 오가노이드에는 없다는 뜻이다. 게다가 같은 bioreactor 안에서 자란 오가노이드들이 서로 다른 bioreactor의 오가노이드들보다 더 비슷해서, bioreactor의 성장 환경이 세포 구성을 정하는 주요 요인으로 보였다. 이런 변동이 크면 질환 변이의 효과를 오가노이드 사이의 차이와 구분하기 어려우므로, 정밀한 실험에 쓰려면 재현성을 높여야 했다.

# 세 가지 접근법과 어셈블로이드

인간 뇌 3차원 배양은 세 갈래로 나눌 수 있다(Pașca 2018). 첫째는 microfluidics(미세유체) 장치를 쓰는 organ-on-a-chip이다. 둘째는 Lancaster 방식의 unguided 오가노이드로, self-organization을 통해 여러 뇌 영역을 동시에 만들지만 재현성이 낮다. 셋째는 Sergiu Pașca가 개발에 기여한 guided 방식의 영역 특이적 spheroid로, 특정 morphogen을 써서 원하는 뇌 영역의 정체성을 유도한다. 서로 다른 영역을 닮은 spheroid를 붙여 회로를 만드는 어셈블로이드(assembloid)도 제시되었다. Dorsal forebrain spheroid와 ventral forebrain spheroid를 붙인 어셈블로이드에서는 interneuron이 이주하는 모습이 재현되었다(Birey et al. 2017). 어셈블로이드와 영역 특이적 오가노이드는 26장에서 다룬다.

# 2013년 프로토콜의 한계와 그 뒤

2013년의 오가노이드는 세포가 외부의 자세한 지시 없이도 발달 중인 뇌를 닮은 구조를 만들 수 있음을 보였다. 한편 혈관이 없어 일정한 크기에서 더 자라지 못했고 중심부 세포가 죽었으며, 영역들이 생겨도 생체와 같은 배치를 이루지 못했다(Lancaster et al. 2013). 2013년 프로토콜이 보고한 세포에는 microglia(미세아교세포)와 myelin(수초)을 만드는 oligodendrocyte가 없었지만, 뒤의 연구에서는 unguided 오가노이드 안에서 microglia가 저절로 생기거나(Ormel et al. 2018) spheroid의 oligodendrocyte가 뉴런의 axon을 myelin으로 감싸기 시작했다(Marton et al. 2019). 2013년 방식의 오가노이드는 조직 비교로 임신 첫 3개월의 뇌에 가장 가깝지만(Lancaster & Knoblich 2014), 250~300일 넘게 키운 피질 spheroid는 출생 후 단계의 전사 상태에 이르렀다(Gordon et al. 2021). 오가노이드의 한계와 극복 방향은 28장에서 다룬다. Stem cell이 3차원 배양에서 층을 이룬 피질 조직을 스스로 만든다는 결과는 2013년 전에도 있었고(Eiraku et al. 2008), 2013년의 오가노이드에서는 여러 뇌 영역이 한 배양 안에서 함께 자랐다. 연구자는 이 조직에서 인간 피질의 세포와 구조를 보고, 유전자에 perturbation을 주고, 발달 과정을 시간에 따라 관찰할 수 있다. 이후 특정 영역만 키우는 오가노이드와 여러 영역을 잇는 어셈블로이드가 나왔고(26장), 태아 뇌의 자료와 맞춰 보는 연구도 이어졌다(27장).

---

References

Bilgic, M., Wu, Q., Suetsugu, T., Shitamukai, A., Tsunekawa, Y., Shimogori, T., Kadota, M., Nishimura, O., Kuraku, S., Kiyonari, H., & Matsuzaki, F. (2023). Truncated radial glia as a common precursor in the late corticogenesis of gyrencephalic mammals. *eLife*, 12, RP91406. doi:10.7554/eLife.91406

Birey, F., Andersen, J., Makinson, C.D., Islam, S., Wei, W., Huber, N., Fan, H.C., Cordes Metzler, K.R., Panagiotakos, G., Thom, N., O'Rourke, N.A., Steinmetz, L.M., Bernstein, J.A., Hallmayer, J., Huguenard, J.R., & Pașca, S.P. (2017). Assembly of functionally integrated human forebrain spheroids. *Nature*, 545(7652), 54–59. doi:10.1038/nature22330

Camp, J.G., Badsha, F., Florio, M., Kanton, S., Gerber, T., Wilsch-Bräuninger, M., Lewitus, E., Sykes, A., Hevers, W., Lancaster, M., Knoblich, J.A., Lachmann, R., Pääbo, S., Huttner, W.B., & Treutlein, B. (2015). Human cerebral organoids recapitulate gene expression programs of fetal neocortex development. *Proceedings of the National Academy of Sciences*, 112(51), 15672–15677. doi:10.1073/pnas.1520760112

Cederquist, G.Y., Asciolla, J.J., Tchieu, J., Walsh, R.M., Cornacchia, D., Resh, M.D., & Studer, L. (2019). Specification of positional identity in forebrain organoids. *Nature Biotechnology*, 37(4), 436–444. doi:10.1038/s41587-019-0085-3

Chambers, S.M., Fasano, C.A., Papapetrou, E.P., Tomishima, M., Sadelain, M., & Studer, L. (2009). Highly efficient neural conversion of human ES and iPS cells by dual inhibition of SMAD signaling. *Nature Biotechnology*, 27(3), 275–280. doi:10.1038/nbt.1529

Chambers, S.M., Qi, Y., Mica, Y., Lee, G., Zhang, X.-J., Niu, L., Bilsland, J., Cao, L., Stevens, E., Whiting, P., Shi, S.-H., & Studer, L. (2012). Combined small-molecule inhibition accelerates developmental timing and converts human pluripotent stem cells into nociceptors. *Nature Biotechnology*, 30(7), 715–720. doi:10.1038/nbt.2249

Eiraku, M., Watanabe, K., Matsuo-Takasaki, M., Kawada, M., Yonemura, S., Matsumura, M., Wataya, T., Nishiyama, A., Muguruma, K., & Sasai, Y. (2008). Self-organized formation of polarized cortical tissues from ESCs and its active manipulation by extrinsic signals. *Cell Stem Cell*, 3(5), 519–532. doi:10.1016/j.stem.2008.09.002

Gordon, A., Yoon, S.-J., Tran, S.S., Makinson, C.D., Park, J.Y., Andersen, J., Valencia, A.M., Horvath, S., Xiao, X., Huguenard, J.R., Pașca, S.P., & Geschwind, D.H. (2021). Long-term maturation of human cortical organoids matches key early postnatal transitions. *Nature Neuroscience*, 24(3), 331–342. doi:10.1038/s41593-021-00802-y

Hansen, D.V., Lui, J.H., Parker, P.R.L., & Kriegstein, A.R. (2010). Neurogenic radial glia in the outer subventricular zone of human neocortex. *Nature*, 464(7288), 554–561. doi:10.1038/nature08845

Hendriks, D., Pagliaro, A., Andreatta, F., Ma, Z., van Giessen, J., Massalini, S., López-Iglesias, C., van Son, G.J.F., DeMartino, J., Damen, J.M.A., Zoutendijk, I., Staliarova, N., Bredenoord, A.L., Holstege, F.C.P., Peters, P.J., Margaritis, T., Chuva de Sousa Lopes, S., Wu, W., Clevers, H., & Artegiani, B. (2024). Human fetal brain self-organizes into long-term expanding organoids. *Cell*, 187(3), 712–732.e38. doi:10.1016/j.cell.2023.12.012

Lancaster, M.A., Renner, M., Martin, C.A., Wenzel, D., Bicknell, L.S., Hurles, M.E., Homfray, T., Penninger, J.M., Jackson, A.P., & Knoblich, J.A. (2013). Cerebral organoids model human brain development and microcephaly. *Nature*, 501(7467), 373–379. doi:10.1038/nature12517

Lancaster, M.A., & Knoblich, J.A. (2014). Generation of cerebral organoids from human pluripotent stem cells. *Nature Protocols*, 9(10), 2329–2340. doi:10.1038/nprot.2014.158

Lancaster, M.A., Corsini, N.S., Wolfinger, S., Gustafson, E.H., Phillips, A.W., Burkard, T.R., Otani, T., Livesey, F.J., & Knoblich, J.A. (2017). Guided self-organization and cortical plate formation in human brain organoids. *Nature Biotechnology*, 35(7), 659–666. doi:10.1038/nbt.3906

Lindhout, F.W., Krienen, F.M., Pollard, K.S., & Lancaster, M.A. (2024). A molecular and cellular perspective on human brain evolution and tempo. *Nature*, 630(8017), 596–608. doi:10.1038/s41586-024-07521-x

Marton, R.M., Miura, Y., Sloan, S.A., Li, Q., Revah, O., Levy, R.J., Huguenard, J.R., & Pașca, S.P. (2019). Differentiation and maturation of oligodendrocytes in human three-dimensional neural cultures. *Nature Neuroscience*, 22(3), 484–491. doi:10.1038/s41593-018-0316-9

Nowakowski, T.J., Pollen, A.A., Sandoval-Espinosa, C., & Kriegstein, A.R. (2016). Transformation of the radial glia scaffold demarcates two stages of human cerebral cortex development. *Neuron*, 91(6), 1219–1227. doi:10.1016/j.neuron.2016.09.005

Ormel, P.R., Vieira de Sá, R., van Bodegraven, E.J., Karst, H., Harschnitz, O., Sneeboer, M.A.M., Johansen, L.E., van Dijk, R.E., Scheefhals, N., Berdenis van Berlekom, A., Ribes Martínez, E., Kling, S., MacGillavry, H.D., van den Berg, L.H., Kahn, R.S., Hol, E.M., de Witte, L.D., & Pasterkamp, R.J. (2018). Microglia innately develop within cerebral organoids. *Nature Communications*, 9(1), 4167. doi:10.1038/s41467-018-06684-2

Pașca, S.P. (2018). The rise of three-dimensional human brain cultures. *Nature*, 553(7689), 437–445. doi:10.1038/nature25032

Quadrato, G., Nguyen, T., Macosko, E.Z., Sherwood, J.L., Min Yang, S., Berger, D.R., Maria, N., Scholvin, J., Goldman, M., Kinney, J.P., Boyden, E.S., Lichtman, J.W., Williams, Z.M., McCarroll, S.A., & Arlotta, P. (2017). Cell diversity and network dynamics in photosensitive human brain organoids. *Nature*, 545(7652), 48–53. doi:10.1038/nature22047

Rosebrock, D., Arora, S., Mutukula, N., Volkman, R., Gralinska, E., Balaskas, A., Aragonés Hernández, A., Buschow, R., Brändl, B., Müller, F.-J., Arndt, P.F., Vingron, M., & Elkabetz, Y. (2022). Enhanced cortical neural stem cell identity through short SMAD and WNT inhibition in human cerebral organoids facilitates emergence of outer radial glial cells. *Nature Cell Biology*, 24(6), 981–995. doi:10.1038/s41556-022-00929-5

Sanchís-Calleja, F., Azbukina, N., Jain, A., He, Z., Okamoto, R., Rusimbi, C., Rifes, P., Rathore, G.S., Santel, M., Janssens, J., Seimiya, M., Eisinger, B., Fleck, J.S., Kirkeby, A., Camp, J.G., & Treutlein, B. (2026). Systematic scRNA-seq screens profile neural organoid response to morphogens. *Nature Methods*, 23(2), 465–478. doi:10.1038/s41592-025-02927-5

van den Brink, S.C., Sage, F., Vértesy, Á., Spanjaard, B., Peterson-Maduro, J., Baron, C.S., Robin, C., & van Oudenaarden, A. (2017). Single-cell sequencing reveals dissociation-induced gene expression in tissue subpopulations. *Nature Methods*, 14(10), 935–936. doi:10.1038/nmeth.4437

Velasco, S., Kedaigle, A.J., Simmons, S.K., Nash, A., Rocha, M., Quadrato, G., Paulsen, B., Nguyen, L., Adiconis, X., Regev, A., Levin, J.Z., & Arlotta, P. (2019). Individual brain organoids reproducibly form cell diversity of the human cerebral cortex. *Nature*, 570(7762), 523–527. doi:10.1038/s41586-019-1289-x

Wilson, P.A., & Hemmati-Brivanlou, A. (1995). Induction of epidermis and inhibition of neural fate by Bmp-4. *Nature*, 376(6538), 331–333. doi:10.1038/376331a0

Xue, X., Kim, Y.S., Ponce-Arias, A.-I., O'Laughlin, R., Yan, R.Z., Kobayashi, N., Tshuva, R.Y., Tsai, Y.-H., Sun, S., Zheng, Y., Liu, Y., Wong, F.C.K., Surani, A., Spence, J.R., Song, H., Ming, G.-L., Reiner, O., & Fu, J. (2024). A patterned human neural tube model using microfluidic gradients. *Nature*, 628(8007), 391–399. doi:10.1038/s41586-024-07204-7

---

> **주요 용어 안내**
>
> **오가노이드(organoid)**: Stem cell이나 조직을 실험실에서 3차원으로 배양하여 실제 장기와 비슷한 구조를 이루게 한 조직. 뇌 오가노이드에서는 태아 뇌의 초기 발달과 비슷하게 progenitor와 뉴런이 생긴다.
>
> **Induced pluripotent stem cell(iPSC, 유도만능줄기세포)**: 피부 세포나 혈액 세포에 야마나카 인자(OCT4, SOX2, KLF4, MYC)를 도입하여 다시 stem cell로 되돌린 세포. 환자 본인의 세포에서 만들 수 있어 질환 모델링에 쓰인다.
>
> **Matrigel(마트리겔)**: 세포 배양에 사용되는 젤 형태의 extracellular matrix(세포외 기질). 세포가 3차원으로 자랄 수 있는 발판을 제공하며, 초기 뇌 오가노이드 프로토콜에서 핵심 재료였다.
>
> **Self-organization(자가 조직화)**: 외부의 지시 없이 세포들이 스스로 구조를 이루는 현상. 뇌 오가노이드에서 VZ와 CP를 닮은 구조가 저절로 만들어지는 것이 대표 사례다.
