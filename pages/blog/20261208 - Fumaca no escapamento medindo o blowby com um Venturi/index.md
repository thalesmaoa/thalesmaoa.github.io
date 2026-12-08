---
title: '<span class="lang-pt">Fumaça no escapamento: medindo o blowby com um Venturi</span><span class="lang-en">Smoke from the tailpipe: measuring blowby with a Venturi</span>'
date: 2026-12-08
image: images/capa-venturi-montado.jpg
categories:
  - "Electronics"
  - "Embedded Systems"
  - "Estudo de Caso"
---

<span class="lang-pt">Apesar de todo o meu amor pelos carros elétricos, ainda não consegui trocar para um completamente elétrico. Seja pelo conforto que a família exige, seja pelo preço dos elétricos, que ainda é alto, continuo me pegando resolvendo problema atrás de problema num motor a combustão cheio de periféricos. Ali tudo pode falhar: de uma pequena borracha de vedação a mecanismos de acionamento bem mais elaborados. A minha vontade mesmo é trabalhar com diagnóstico e manutenção de veículos elétricos. Mas, por enquanto, ainda é o diesel que me dá trabalho.</span><span class="lang-en">Despite all my love for electric cars, I still haven't managed to switch to a fully electric one. Whether because of what the family needs in comfort or because electric cars are still expensive, I keep finding myself solving one problem after another in a combustion engine full of peripherals. Anything can fail there: from a small rubber seal to much more elaborate actuation mechanisms. What I really want is to work on diagnosing and maintaining electric vehicles. But for now, it is still diesel that keeps me busy.</span>

![<span class="lang-pt">O medidor Venturi impresso em 3D, em circuito fechado: o gás do suspiro passa pelo Venturi e a curva em U o devolve para a admissão.</span><span class="lang-en">The 3D-printed Venturi meter in a closed loop: the PCV gas goes through the Venturi and the U-bend returns it to the intake.</span>](images/capa-venturi-montado.jpg)

<span class="lang-pt">Desta vez foi um OM642, o V6 3.0 turbodiesel da Mercedes. O sintoma: muita fumaça no escapamento, principalmente em marcha lenta. O veredito do mecânico veio rápido: **anéis de pistão**. Com os anéis gastos, a pressão da combustão passa para o cárter (o tal *blowby*), a válvula PCV (de *Positive Crankcase Ventilation*), que aqui no Brasil todo mundo chama de **suspiro**, manda esse vapor de óleo de volta para a admissão, o motor queima esse óleo e a fumaça sai pelo escapamento.</span><span class="lang-en">This time it was an OM642, Mercedes' 3.0 V6 turbodiesel. The symptom: lots of smoke from the tailpipe, mostly at idle. The mechanic's verdict came fast: **piston rings**. With worn rings, combustion pressure leaks into the crankcase (the so-called *blowby*), the engine breather (the PCV valve, for *Positive Crankcase Ventilation*) sends that oil vapor back into the intake, the engine burns the oil and the smoke comes out of the tailpipe.</span>

<span class="lang-pt">Faz sentido no papel. Só que esse motor tem cerca de 120 mil km. Condenar os anéis de um V6 diesel desse nível com essa quilometragem não me descia. E trocar anéis é abrir o motor. Antes disso, eu queria um número. E é aqui que começa a parte divertida.</span><span class="lang-en">It makes sense on paper. But this engine has only about 120,000 km. Condemning the rings of a V6 diesel of this caliber at that mileage just didn't sit right with me. And replacing rings means opening the engine. Before that, I wanted a number. And this is where the fun part starts.</span>

## <span class="lang-pt">Escolhendo o sensor</span><span class="lang-en">Choosing the sensor</span>

<span class="lang-pt">Antes de qualquer medição, eu precisava de um sensor diferencial de baixa pressão, estável e de preço acessível, que servisse tanto para a pressão do cárter (dezenas de pascal) quanto, depois, para o Venturi (até 1000 Pa). Comparei algumas opções:</span><span class="lang-en">Before any measurement, I needed a stable, affordable low-pressure differential sensor that would work both for the crankcase pressure (tens of pascals) and, later, for the Venturi (up to 1000 Pa). I compared a few options:</span>

| <span class="lang-pt">Sensor</span><span class="lang-en">Sensor</span> | <span class="lang-pt">Faixa</span><span class="lang-en">Range</span> | <span class="lang-pt">Observação</span><span class="lang-en">Note</span> |
|---|---|---|
| MPX5010 / MPX10DP | 10 kPa | <span class="lang-pt">faixa larga demais para 1000 Pa</span><span class="lang-en">range too wide for 1000 Pa</span> |
| MPX5004 | 3,92 kPa | <span class="lang-pt">analógico</span><span class="lang-en">analog</span> |
| Sensirion SDP810-500Pa | ±500 Pa | <span class="lang-pt">excelente, mas ~R$ 87 e satura em 500 Pa</span><span class="lang-en">excellent, but ~R$ 87 and saturates at 500 Pa</span> |
| **XGZP6897D** | **±2,5 kPa** | **<span class="lang-pt">digital (I²C), ~R$ 45</span><span class="lang-en">digital (I²C), ~R$ 45</span>** |

<span class="lang-pt">Fiquei com o XGZP6897D e não me arrependo. Ele é digital, tem compensação de temperatura e faixa folgada. Mas o que me conquistou foi a estabilidade: deixei ele ligado por 48 horas e o zero passou de 5 Pa para 10 Pa e ficou ali, parado. Ele deu um banho num transmissor diferencial da Mamac que eu uso no trabalho, que deriva bem mais. Pelo preço, é difícil achar coisa melhor.</span><span class="lang-en">I went with the XGZP6897D and I don't regret it. It is digital, temperature-compensated and has plenty of range. But what won me over was its stability: I left it on for 48 hours and the zero moved from 5 Pa to 10 Pa and stayed there, rock steady. It beat a Mamac differential transmitter I use at work, which drifts a lot more. For the price, it is hard to find anything better.</span>

## <span class="lang-pt">A placa</span><span class="lang-en">The board</span>

<span class="lang-pt">A placa foi desenhada no KiCad em torno de um ESP32-S2 mini. Como ela vive no cofre do motor e é alimentada pelos 12 V do carro, a entrada leva fusível PTC, diodo contra inversão, TVS e zener para os transientes, antes do regulador chaveado (LM2596) e do linear de 3,3 V. Um cuidado de layout: o sensor é sensível a temperatura, então ele não deve ficar perto do que esquenta, como os reguladores, nem encostado em pontos quentes do motor.</span><span class="lang-en">The board was designed in KiCad around an ESP32-S2 mini. Since it lives in the engine bay and runs on the car's 12 V, the input has a PTC fuse, a reverse-polarity diode, a TVS and zeners for transients, ahead of the switching regulator (LM2596) and the 3.3 V linear regulator. One layout caveat: the sensor is temperature-sensitive, so it should not sit near anything that heats up, like the regulators, nor against hot spots on the engine.</span>

![<span class="lang-pt">A placa em 3D: ESP32-S2 mini, sensor XGZP6897D (±2,5 kPa) e a proteção da entrada de 12 V. O módulo LM2596 vai na área "Input/Output".</span><span class="lang-en">The board in 3D: ESP32-S2 mini, XGZP6897D sensor (±2.5 kPa) and the 12 V input protection. The LM2596 module sits in the "Input/Output" area.</span>](images/pcb-sensor-3d.png){width=70% fig-align="center"}

## <span class="lang-pt">Pressão no cárter</span><span class="lang-en">Crankcase pressure</span>

<span class="lang-pt">Com a placa pronta, o primeiro teste foi fácil: ligar uma tomada do sensor ao tubo da vareta e medir a pressão dentro do cárter. Com o suspiro ligado, deu cerca de **+40 Pa em marcha lenta** e praticamente zero a 2000 rpm. Ou seja, o suspiro está dando conta. Só que esse teste não quantifica o blowby: a válvula do suspiro regula e segura a pressão no cárter até saturar, então um motor com mais blowby pode mostrar a mesma pressão.</span><span class="lang-en">With the board ready, the first test was easy: connect one sensor port to the dipstick tube and measure the pressure inside the crankcase. With the PCV connected, it read about **+40 Pa at idle** and practically zero at 2000 rpm. In other words, the breather is coping. But this test does not quantify blowby: the PCV valve regulates and holds crankcase pressure until it saturates, so an engine with more blowby can show the same pressure.</span>

![<span class="lang-pt">Tomada de pressão do cárter pelo tubo da vareta.</span><span class="lang-en">Crankcase pressure tap through the dipstick tube.</span>](images/tomada-pressao-carter.jpg){width=70% fig-align="center"}

![<span class="lang-pt">Placa, mangueiras e fios no cofre do motor durante a medição da pressão no cárter.</span><span class="lang-en">Board, hoses and wires in the engine bay while measuring crankcase pressure.</span>](images/instalacao-sensor-capo.jpg)

<span class="lang-pt">Para saber quanto gás está passando, é preciso medir **vazão**, com a mesma placa. E para medir vazão de gás com pouca perda de carga e nenhuma peça móvel, a ferramenta clássica é o tubo de Venturi.</span><span class="lang-en">To know how much gas is going through, you need to measure **flow**, with the same board. And to measure gas flow with little pressure loss and no moving parts, the classic tool is the Venturi tube.</span>

## <span class="lang-pt">O medidor Venturi</span><span class="lang-en">The Venturi meter</span>

<span class="lang-pt">A ideia do Venturi é simples: o gás acelera ao passar por um estreitamento (a garganta), e essa aceleração derruba a pressão estática. Medindo a diferença de pressão entre a entrada e a garganta, sai a vazão:</span><span class="lang-en">The idea behind a Venturi is simple: the gas speeds up as it passes through a narrowing (the throat), and that acceleration drops the static pressure. By measuring the pressure difference between the inlet and the throat, you get the flow:</span>

$$
Q = C_d \, A_2 \sqrt{\frac{2\,\Delta P}{\rho\,(1-\beta^4)}}, \qquad \beta = \frac{d_2}{d_1}, \qquad \rho = \frac{p}{R\,T}
$$

<span class="lang-pt">Modelei tudo no Onshape de forma paramétrica: as variáveis de projeto entram numa tabela e a geometria se ajusta sozinha. O ponto de projeto foi **1000 Pa de diferencial a 3 g/s** (cerca de 144 L/min), bem acima do que eu esperava medir, para o sensor nunca saturar. A partir daí:</span><span class="lang-en">I modeled everything in Onshape parametrically: the design variables go into a table and the geometry adjusts itself. The design point was **1000 Pa differential at 3 g/s** (about 144 L/min), well above what I expected to measure, so the sensor would never saturate. From there:</span>

| <span class="lang-pt">Parâmetro</span><span class="lang-en">Parameter</span> | <span class="lang-pt">Valor</span><span class="lang-en">Value</span> |
|---|---|
| <span class="lang-pt">Diâmetro de entrada, $d_1$</span><span class="lang-en">Inlet diameter, $d_1$</span> | 28 mm |
| <span class="lang-pt">Diâmetro da garganta, $d_2$</span><span class="lang-en">Throat diameter, $d_2$</span> | 8,80 mm (β = 0,31) |
| <span class="lang-pt">Velocidade na garganta no ponto de projeto</span><span class="lang-en">Throat velocity at the design point</span> | 41 m/s (Mach 0,12) |
| <span class="lang-pt">Ângulo do divergente</span><span class="lang-en">Diffuser angle</span> | 11° (5,5° <span class="lang-pt">de cada lado</span><span class="lang-en">per side</span>) |
| <span class="lang-pt">Coeficiente de descarga, $C_d$</span><span class="lang-en">Discharge coefficient, $C_d$</span> | 0,96 (<span class="lang-pt">de projeto, não calibrado</span><span class="lang-en">design value, not calibrated</span>) |

<span class="lang-pt">Mach 0,12 confirma que dá para tratar o gás como incompressível. O divergente suave recupera boa parte da pressão, então o Venturi quase não atrapalha o escoamento do cárter.</span><span class="lang-en">Mach 0.12 confirms the gas can be treated as incompressible. The gentle diffuser recovers most of the pressure, so the Venturi barely gets in the way of the crankcase flow.</span>

![<span class="lang-pt">O Venturi no Onshape, com as duas tomadas de pressão: entrada e garganta.</span><span class="lang-en">The Venturi in Onshape, with its two pressure taps: inlet and throat.</span>](images/venturi-onshape-isometrica.png)

<span class="lang-pt">Imprimi em 3D em duas partes: o Venturi e um bocal de entrada de 28 mm, que garante um trecho reto antes da primeira tomada. Depois veio uma curva em U para fechar o circuito no motor.</span><span class="lang-en">I 3D-printed it in two parts: the Venturi and a 28 mm inlet nozzle, which provides a straight run before the first tap. Then came a U-bend to close the loop on the engine.</span>

![<span class="lang-pt">Venturi montado na bancada.</span><span class="lang-en">Venturi assembled on the bench.</span>](images/venturi-bancada.jpg){width=50% fig-align="center"}

## <span class="lang-pt">Vazão em tempo real com o ESPHome</span><span class="lang-en">Real-time flow with ESPHome</span>

<span class="lang-pt">O firmware é ESPHome. O ESP lê o sensor a 20 Hz, calcula a vazão a cada leitura e publica a média de 1 s. Calcular a média sobre a vazão, e não sobre a pressão, importa: o cárter pulsa, e a raiz quadrada não é linear. A densidade é corrigida pela temperatura do próprio sensor e pela pressão barométrica local, e o offset, o $C_d$ e a pressão barométrica podem ser ajustados pela página web do ESP, com um botão para zerar o offset com o motor desligado. Tudo vai por MQTT para o meu servidor e aparece no Grafana.</span><span class="lang-en">The firmware is ESPHome. The ESP reads the sensor at 20 Hz, computes the flow at every reading and publishes a 1 s average. Averaging the flow rather than the pressure matters: the crankcase pulses, and the square root is not linear. Density is corrected using the sensor's own temperature and the local barometric pressure, and the offset, $C_d$ and barometric pressure can be tuned from the ESP's web page, with a button to zero the offset with the engine off. Everything goes over MQTT to my server and shows up in Grafana.</span>


## <span class="lang-pt">O teste</span><span class="lang-en">The test</span>

<span class="lang-pt">No teste aberto, a saída do suspiro é desviada para o Venturi e descarrega na atmosfera. Para toda a vazão passar pelo medidor, a entrada do suspiro na admissão precisa ser tampada (senão o motor aspira ar não medido) e os outros caminhos precisam ser vedados: bocal de óleo e tubo da vareta.</span><span class="lang-en">In the open test, the PCV outlet is diverted to the Venturi and discharges to atmosphere. For all the flow to go through the meter, the PCV inlet on the intake must be plugged (otherwise the engine draws unmetered air) and the other paths must be sealed: oil filler cap and dipstick tube.</span>

<span class="lang-pt">No primeiro teste, com o motor frio, esqueci o tubo da vareta aberto. Então os números abaixo são um limite inferior: parte do gás escapou sem passar pelo Venturi.</span><span class="lang-en">In the first test, with a cold engine, I left the dipstick tube open. So the numbers below are a lower bound: some of the gas escaped without going through the Venturi.</span>

![<span class="lang-pt">Teste aberto com o motor frio (limite inferior). À esquerda, a vazão ao longo do tempo; à direita, a média por rotação com intervalo de 95 %. A linha pontilhada é a referência de ~48 L/min do vídeo citado abaixo.</span><span class="lang-en">Open test with a cold engine (lower bound). Left, flow over time; right, mean per engine speed with 95 % interval. The dotted line is the ~48 L/min reference from the video cited below.</span>](images/vazao-blowby-teste-aberto-frio.png)

<span class="lang-pt">Repeti com o motor quente e tudo vedado. Duas medições em marcha lenta deram o mesmo valor:</span><span class="lang-en">I repeated it with the engine hot and everything sealed. Two idle measurements gave the same value:</span>

| <span class="lang-pt">Condição</span><span class="lang-en">Condition</span> | ΔP | <span class="lang-pt">Vazão</span><span class="lang-en">Flow</span> |
|---|---|---|
| <span class="lang-pt">Marcha lenta, motor quente</span><span class="lang-en">Idle, hot engine</span> | 84 Pa | ~45 L/min |
| <span class="lang-pt">Acelerada curta</span><span class="lang-en">Short rev</span> | 114 Pa | ~52 L/min |

<span class="lang-pt">Dois detalhes que me deixaram confiante no medidor: a repetibilidade entre os testes, e o fato de que, mesmo com um $C_d$ pessimista de 0,85, a marcha lenta não cai abaixo de 40 L/min. Além disso, a vazão quase não cresce com a rotação, o que não é a cara clássica de anel gasto.</span><span class="lang-en">Two details made me trust the meter: the repeatability between tests, and the fact that even with a pessimistic $C_d$ of 0.85, idle flow doesn't drop below 40 L/min. Also, the flow barely grows with engine speed, which is not the classic signature of worn rings.</span>

<span class="lang-pt">Mas 45 L/min é muito ou pouco? A Mercedes não publica esse número, e as "faixas de referência" que circulam por aí não têm fonte. A melhor referência que encontrei foi [um vídeo de uma oficina russa](https://www.youtube.com/watch?v=wbrkZCneOAU) que mede o blowby de um OM642 com rotâmetro, pelo bocal de óleo, em marcha lenta: pouco menos de **2,9 m³/h (≈ 48 L/min)**, considerado normal para esse motor. No mesmo vídeo, a pressão normal no cárter fica em torno de **2 mbar (200 Pa)**. Os meus 45 L/min e +40 Pa caem dentro disso.</span><span class="lang-en">But is 45 L/min a lot or a little? Mercedes doesn't publish this number, and the "reference ranges" floating around have no source. The best reference I found was [a video from a Russian shop](https://www.youtube.com/watch?v=wbrkZCneOAU) that measures the blowby of an OM642 with a rotameter, through the oil filler, at idle: just under **2.9 m³/h (≈ 48 L/min)**, considered normal for this engine. In the same video, normal crankcase pressure is around **2 mbar (200 Pa)**. My 45 L/min and +40 Pa fall within that.</span>

## <span class="lang-pt">E o motor?</span><span class="lang-en">And the engine?</span>

<span class="lang-pt">Com o scanner, a correção de suavidade de marcha mostrou um cilindro destoando dos outros: o cilindro 6 pedia −1,57 mg por curso, enquanto os demais ficavam entre +0,09 e +0,72. O bico desse cilindro foi para a retífica, que gerou códigos IMA novos para trocar os bicos de posição. Se a anomalia acompanhar o bico, o culpado está achado; se ficar no cilindro 6, o problema é do cilindro.</span><span class="lang-en">With the scan tool, the smooth-running correction showed one cylinder out of line with the others: cylinder 6 was asking for −1.57 mg per stroke, while the rest stayed between +0.09 and +0.72. That injector went to the shop, which generated new IMA codes so the injectors could be swapped between positions. If the anomaly follows the injector, the culprit is found; if it stays on cylinder 6, the problem is the cylinder.</span>

<span class="lang-pt">Valeu a pena. A vazão de blowby está na faixa considerada normal para esse motor, a pressão no cárter também, e o suspiro dá conta do recado. Hipótese dos anéis descartada, e o foco foi para o bico. Ainda assim, espero que seja a última vez que eu precise fazer esse tipo de diagnóstico. É ótimo para aprender, mas me frustra pensar em todo o diesel mal queimado que foi parar na atmosfera no caminho.</span><span class="lang-en">It was worth it. The blowby flow is within what is considered normal for this engine, so is the crankcase pressure, and the PCV handles it fine. Ring hypothesis ruled out, and the focus moved to the injector. Still, I hope this is the last time I have to do this kind of diagnosis. It is great for learning, but it frustrates me to think of all the badly burned diesel that went into the atmosphere along the way.</span>
