# Fundamentação matemática complementar

Esta seção apresenta as relações matemáticas auxiliares utilizadas pelo programa para a resolução dos problemas de dimensionamento e verificação de condutos sob pressão. São abordados o número de Reynolds, a viscosidade cinemática da água e a determinação da perda de carga total.

## 1. Número de Reynolds

O número de Reynolds é um parâmetro adimensional utilizado para caracterizar o regime de escoamento de um fluido. Ele representa a relação entre as forças de inércia e as forças viscosas atuantes no escoamento.

Para o escoamento em condutos circulares, é calculado por:

$$
Re=\frac{VD}{\nu}
$$

Em que:

- $Re$ = número de Reynolds (adimensional);
- $V$ = velocidade média do escoamento (m/s);
- $D$ = diâmetro interno do conduto (m);
- $\nu$ = viscosidade cinemática do fluido (m²/s).

A partir do número de Reynolds, o escoamento é classificado em três regimes:

- **Regime laminar:** $Re<2000$;
- **Regime de transição:** $2000\leq Re\leq4000$;
- **Regime turbulento:** $Re>4000$.

Essa classificação é importante para a determinação do fator de atrito utilizado na equação de Darcy-Weisbach.

No programa, para o regime laminar, o fator de atrito é calculado pela expressão:

$$
f=\frac{64}{Re}
$$

Para o regime turbulento, utiliza-se a equação de Colebrook-White, apresentada na seção de Fundamentação Matemática do README.md. A faixa de transição não possui método de cálculo implementado.

## 2. Viscosidade cinemática da água

A viscosidade cinemática representa a relação entre a viscosidade dinâmica e a massa específica do fluido, estando relacionada à resistência do fluido ao escoamento e em função da temperatura que o fluido se encontra. Sua determinação é importante para o cálculo do número de Reynolds e, consequentemente, para a identificação do regime de escoamento. O programa utiliza essa relação para determinar a viscosidade cinemática a partir da temperatura informada pelo usuário. O valor obtido é empregado no cálculo do número de Reynolds e nas demais relações hidráulicas que dependem dessa propriedade.

Para a água, o material de referência utilizado no desenvolvimento do programa apresenta a seguinte expressão empírica em função da temperatura:

$$
\nu=\frac{1,78\times10^{-6}}{1+0,0337T+0,000221T^2}
$$

Em que:

- $\nu$ = viscosidade cinemática da água (m²/s);
- $T$ = temperatura da água (°C).

## 3. Perda de carga total

A perda de carga total corresponde à redução de energia mecânica do fluido ao longo do percurso no conduto, decorrente dos efeitos de atrito entre o fluido e as paredes internas da tubulação.

Para a perda de carga distribuída, a equação de Darcy-Weisbach pode ser expressa em função do comprimento do conduto:

$$
h_f=f\frac{L}{D}\frac{V^2}{2g}
$$

Em que:

- $h_f$ = perda de carga total (m);
- $f$ = fator de atrito de Darcy (adimensional);
- $L$ = comprimento do conduto (m);
- $D$ = diâmetro interno do conduto (m);
- $V$ = velocidade média do escoamento (m/s);
- $g$ = aceleração da gravidade (m/s²).

A perda de carga total também pode ser obtida pelo produto entre a perda de carga unitária e o comprimento do conduto:

$$
h_f=J\cdot L
$$

Em que:

- $J$ = perda de carga unitária (m/m);
- $L$ = comprimento do conduto (m).

### 3.1 Determinação da perda de carga unitária pelas cotas dos reservatórios

Quando a perda de carga unitária não é informada diretamente, o programa permite determiná-la a partir do comprimento do conduto e das cotas dos dois reservatórios.

Considerando a diferença de cotas entre os reservatórios como a perda de carga total, tem-se:

$$
h_f=z_1-z_2
$$

Assim, a perda de carga unitária é calculada por:

$$
J=\frac{h_f}{L}
$$

ou, substituindo a expressão anterior:

$$
J=\frac{z_1-z_2}{L}
$$

Em que:

- $z_1$ = cota do nível de água do reservatório inicial (m);
- $z_2$ = cota do nível de água do reservatório final (m);
- $h_f$ = perda de carga total (m);
- $L$ = comprimento do conduto (m);
- $J$ = perda de carga unitária (m/m).

Essa relação é utilizada pelo programa quando o usuário opta por informar o comprimento e as cotas dos reservatórios, em vez de fornecer diretamente a perda de carga unitária.

## 4. Conversões de unidades

Apesar da unidade de medida de alguns dados de entrada solicitados não estarem no Sistema Internacional de Unidades (SI), o programa realiza os cálculos com os dados nas unidades do SI, portanto, para garantir a consistência dimensional das equações, o programa realiza conversões das grandezas informadas pelo usuário para o Sistema Internacional de Unidades.

As conversões utilizadas são:

**Vazão:**

$$
Q_{(m^3/s)}=\frac{Q_{(L/s)}}{1000}
$$

**Diâmetro:**

$$
D_{(m)}=\frac{D_{(mm)}}{1000}
$$

**Rugosidade absoluta:**

$$
\varepsilon_{(m)}=\frac{\varepsilon_{(mm)}}{1000}
$$

Internamente, os cálculos são realizados utilizando as seguintes unidades:

| Grandeza | Unidade |
|---|---|
| Vazão | m³/s |
| Velocidade | m/s |
| Diâmetro | m |
| Rugosidade absoluta | m |
| Perda de carga total | m |
| Perda de carga unitária | m/m |
| Viscosidade cinemática | m²/s |
| Aceleração da gravidade | m/s² |

O programa adota o valor de $g=9,806\ \text{m/s}^2$ para a aceleração da gravidade.

---

**Observação:** As relações apresentadas complementam as equações centrais descritas no README.md e são utilizadas nas rotinas de cálculo implementadas no programa.

## 5. Hipóteses de aplicação

Os modelos matemáticos utilizados pelo programa são aplicáveis ao cálculo de escoamento em condutos forçados, considerando as seguintes hipóteses:

1. **Conduto circular e completamente cheio:** considera-se que a tubulação possui seção transversal circular e opera completamente preenchida por água.

2. **Escoamento permanente:** as grandezas hidráulicas, como vazão e velocidade, são consideradas constantes ao longo do tempo.

3. **Água como fluido de cálculo:** as propriedades físicas da água são determinadas em função da temperatura informada pelo usuário. Para os cálculos, utiliza-se a viscosidade cinemática estimada pela expressão apresentada neste documento.

4. **Diâmetro e rugosidade uniformes:** considera-se que o conduto possui diâmetro interno e rugosidade absoluta constantes ao longo do trecho analisado.

5. **Perdas de carga distribuídas:** o cálculo utiliza a equação de Darcy-Weisbach para representar as perdas distribuídas ao longo do comprimento do conduto. As perdas localizadas, como as provocadas por curvas, válvulas, entradas e saídas, não são consideradas explicitamente.

6. **Escoamento em regime laminar ou turbulento:** o programa utiliza a expressão \(f=64/Re\) para o regime laminar e a equação de Colebrook-White para o regime turbulento. Para a faixa de transição, entre \(Re=2000\) e \(Re=4000\), o programa não realiza o cálculo do fator de atrito.

7. **Determinação da perda de carga a partir das cotas:** quando o usuário opta por informar o comprimento e as cotas dos reservatórios, considera-se que a diferença entre os níveis de energia disponíveis corresponde à perda de carga no trecho. Essa simplificação pressupõe reservatórios com pressão atmosférica nas superfícies livres e velocidades superficiais desprezíveis.

Essas hipóteses delimitam as condições de aplicação dos modelos e devem ser consideradas na interpretação dos resultados apresentados pelo programa.


## 6. Exemplos completos de resolução

Os exemplos a seguir apresentam três aplicações do programa: dimensionamento de um conduto (tipo 1), verificação hidráulica (tipo 7) e determinação da rugosidade absoluta (tipo 10).

Os três casos utilizam o mesmo trecho de tubulação e as mesmas condições de escoamento, variando apenas os dados fornecidos e as grandezas determinadas.

### 6.1. Exemplo 1 — Dimensionamento do conduto (tipo 1)

**Objetivo:** determinar o diâmetro interno necessário e a velocidade média do escoamento, conhecendo a vazão, a rugosidade absoluta e a perda de carga unitária.

**Dados de entrada:**

| Grandeza | Valor |
|---|---:|
| Vazão $Q$ | 47,1 L/s |
| Rugosidade absoluta $\varepsilon$ | 0,06 mm |
| Comprimento $L$ | 1104 m |
| Cota do reservatório 1 $z_1$ | 84 m |
| Cota do reservatório 2 $z_2$ | 68 m |
| Temperatura $T$ | 25 °C |

**Etapa 1 — Determinação da perda de carga unitária**

Como foram informados o comprimento e as cotas dos reservatórios, o programa determina a perda de carga total pela diferença entre os níveis:


$$
h_f=z_1-z_2=84-68=16\ \text{m}
$$


A perda de carga unitária é:

$$
J=\frac{h_f}{L}=\frac{16}{1104}
$$

$$
\boxed{J=0{,}01449275\ \text{m/m}}
$$

**Etapa 2 — Conversão das unidades**

As unidades são convertidas para o Sistema Internacional:

$$
Q=\frac{47{,}1}{1000}=0{,}0471\ \text{m}^3/\text{s}
$$

$$
\varepsilon=\frac{0{,}06}{1000}=0{,}00006\ \text{m}
$$

**Etapa 3 — Determinação da viscosidade cinemática**

Para $T=25\,^\circ\text{C}$:

$$
\nu=\frac{1{,}78\times10^{-6}}{1+0{,}0337(25)+0{,}000221(25)^2}
$$

$$
\nu\approx8{,}9871\times10^{-7}\ \text{m}^2/\text{s}
$$

**Etapa 4 — Determinação do diâmetro**

O diâmetro é a incógnita do problema. Para cada diâmetro tentativo, o programa calcula a área da seção transversal:

$$
A=\frac{\pi D^2}{4}
$$

Em seguida, determina a velocidade pela continuidade:

$$
V=\frac{Q}{A}=\frac{4Q}{\pi D^2}
$$

Com a velocidade, calcula o número de Reynolds:

$$
Re=\frac{VD}{\nu}
$$

Como o escoamento resultante é turbulento, o fator de atrito é determinado pela equação de Colebrook-White:

$$
\frac{1}{\sqrt f}=-2\log_{10}\left(\frac{\varepsilon}{3{,}71D}+\frac{2{,}51}{Re\sqrt f}\right)
$$

Por fim, calcula a perda de carga unitária pela equação de Darcy-Weisbach:

$$
J(D)=f\frac{V^2}{2gD}
$$

O programa ajusta o diâmetro por um processo iterativo de bisseção até encontrar um valor para o qual a perda unitária calculada seja compatível com a perda unitária informada.

**Resultados obtidos pelo programa:**

| Grandeza | Resultado |
|---|---:|
| Diâmetro interno $D$ | 184,4 mm |
| Velocidade média $V$ | 1,7631 m/s |

A solução corresponde aproximadamente a um número de Reynolds de $3{,}62\times10^5$, caracterizando regime turbulento.

**Interpretação:** para transportar a vazão de 47,1 L/s no trecho considerado, com rugosidade absoluta de 0,06 mm e perda unitária de aproximadamente 0,01449 m/m, o programa determina um diâmetro interno de aproximadamente 184,4 mm.

### 6.2. Exemplo 2 — Verificação hidráulica (tipo 7)

**Objetivo:** determinar a velocidade média e a vazão que escoa em um conduto de diâmetro e rugosidade conhecidos, submetido a uma perda de carga unitária conhecida.

**Dados de entrada:**

| Grandeza | Valor |
|---|---:|
| Diâmetro interno $D$ | 184 mm |
| Rugosidade absoluta $\varepsilon$ | 0,5 mm |
| Comprimento $L$ | 1104 m |
| Cota do reservatório 1 $z_1$ | 84 m |
| Cota do reservatório 2 $z_2$ | 68 m |
| Temperatura $T$ | 25 °C |

**Etapa 1 — Determinação da perda de carga unitária**

A perda de carga total é:

$$
h_f=z_1-z_2=84-68=16\ \text{m}
$$

Logo:

$$
J=\frac{16}{1104}
$$

$$
\boxed{J=0{,}01449275\ \text{m/m}}
$$

**Etapa 2 — Conversão das unidades**

$$
D=\frac{184}{1000}=0{,}184\ \text{m}
$$

$$
\varepsilon=\frac{0{,}5}{1000}=0{,}0005\ \text{m}
$$

A viscosidade cinemática, para $25\,^\circ\text{C}$, é:

$$
\nu\approx8{,}9871\times10^{-7}\ \text{m}^2/\text{s}
$$

**Etapa 3 — Determinação da velocidade**

Como o escoamento é turbulento, o programa combina Darcy-Weisbach e Colebrook-White para obter a expressão explícita da velocidade.

Define-se inicialmente:

$$
U=\sqrt{2gJD}
$$

Substituindo os dados:

$$
U=\sqrt{2(9{,}806)(0{,}01449275)(0{,}184)}
$$

$$
U\approx0{,}228689\ \text{m/s}
$$

A velocidade é então calculada por:

$$
V=-2U\log_{10}\left(\frac{\varepsilon}{3{,}71D}+\frac{2{,}51\nu}{DU}\right)
$$

Substituindo os valores:

$$
V\approx1{,}41995\ \text{m/s}
$$

**Etapa 4 — Verificação do regime de escoamento**

$$
Re=\frac{VD}{\nu}
$$

$$
Re\approx\frac{1{,}41995(0{,}184)}{8{,}9871\times10^{-7}}
$$

$$
Re\approx2{,}91\times10^5
$$

Portanto, o escoamento é turbulento, condição compatível com a aplicação de Colebrook-White.

**Etapa 5 — Determinação da vazão**

Pela equação da continuidade:

$$
Q=AV=\frac{\pi D^2}{4}V
$$

$$
Q=\frac{\pi(0{,}184)^2}{4}(1{,}41995)
$$

$$
Q\approx0{,}0377571\ \text{m}^3/\text{s}
$$

Convertendo para litros por segundo:

$$
Q\approx37{,}7571\ \text{L/s}
$$

**Resultados obtidos pelo programa:**

| Grandeza | Resultado |
|---|---:|
| Velocidade média $V$ | 1,4200 m/s |
| Vazão $Q$ | 37,7571 L/s |

**Interpretação:** para o conduto de 184 mm de diâmetro interno e rugosidade absoluta de 0,5 mm, submetido à perda unitária calculada a partir das cotas dos reservatórios, o programa determina uma vazão de aproximadamente 37,76 L/s.

### 6.3. Exemplo 3 — Determinação da rugosidade absoluta (tipo 10)

**Objetivo:** determinar a rugosidade absoluta de um conduto, conhecendo seu diâmetro interno, a velocidade média e a perda de carga unitária.

**Dados de entrada:**

| Grandeza | Valor |
|---|---:|
| Velocidade média $V$ | 1,419950794 m/s |
| Diâmetro interno $D$ | 184 mm |
| Comprimento $L$ | 1104 m |
| Cota do reservatório 1 $z_1$ | 84 m |
| Cota do reservatório 2 $z_2$ | 68 m |
| Temperatura $T$ | 25 °C |

**Etapa 1 — Determinação da perda de carga unitária**

$$
h_f=z_1-z_2=84-68=16\ \text{m}
$$

$$
J=\frac{h_f}{L}=\frac{16}{1104}
$$

$$
\boxed{J=0{,}01449275\ \text{m/m}}
$$

**Etapa 2 — Conversão das unidades e propriedades da água**

$$
D=0{,}184\ \text{m}
$$

Para $T=25\,^\circ\text{C}$:

$$
\nu\approx8{,}9871\times10^{-7}\ \text{m}^2/\text{s}
$$

**Etapa 3 — Determinação do número de Reynolds**

$$
Re=\frac{VD}{\nu}
$$

$$
Re\approx
\frac{1{,}419950794(0{,}184)}{8{,}9871\times10^{-7}}
$$

$$
Re\approx2{,}91\times10^5
$$

O escoamento é turbulento, permitindo a aplicação da equação de Colebrook-White.

**Etapa 4 — Determinação do fator de atrito**

Isolando o fator de atrito na equação de Darcy-Weisbach:

$$
J=f\frac{V^2}{2gD}
$$

Obtém-se:

$$
f=\frac{2gDJ}{V^2}
$$

Substituindo os dados:

$$
f=\frac{2(9{,}806)(0{,}184)(0{,}01449275)}{(1{,}419950794)^2}
$$

$$
f\approx0{,}025938
$$

**Etapa 5 — Determinação da rugosidade absoluta**

A equação de Colebrook-White pode ser reorganizada para isolar a rugosidade absoluta:

$$
\varepsilon=3{,}71D\left[10^{-\frac{1}{2\sqrt f}}-\frac{2{,}51}{Re\sqrt f}\right]
$$

Substituindo os valores calculados:

$$
\varepsilon\approx0{,}0005\ \text{m}
$$

Convertendo para milímetros:

$$
\boxed{\varepsilon\approx0{,}5\ \text{mm}}
$$

**Etapa 6 — Determinação da vazão**

Pela continuidade:

$$
Q=\frac{\pi D^2}{4}V
$$

$$
Q=\frac{\pi(0{,}184)^2}{4}(1{,}419950794)
$$

$$
\boxed{Q\approx37{,}7571\ \text{L/s}}
$$

**Resultados obtidos pelo programa:**

| Grandeza | Resultado |
|---|---:|
| Rugosidade absoluta $\varepsilon$ | aproximadamente 0,5 mm |
| Vazão $Q$ | 37,7571 L/s |

**Interpretação:** conhecendo a velocidade, o diâmetro e a perda de carga unitária, o programa recupera a rugosidade absoluta do conduto. O resultado de aproximadamente 0,5 mm coincide com o valor utilizado como dado de entrada no exemplo de verificação hidráulica.

### 6.4. Comparação dos exemplos

Os três exemplos representam diferentes formas de aplicação das equações de continuidade, Darcy-Weisbach e Colebrook-White.

| Tipo de problema | Dados conhecidos | Grandezas determinadas |
|---|---|---|
| Tipo 1 — Dimensionamento | $Q$, $J$, $\varepsilon$ | $D$, $V$ |
| Tipo 7 — Verificação | $D$, $J$, $\varepsilon$ | $V$, $Q$ |
| Tipo 10 — Rugosidade | $V$, $D$, $J$ | $\varepsilon$ , $Q$ |

Os resultados dos exemplos de verificação e determinação da rugosidade são coerentes entre si: os valores de velocidade e vazão obtidos no tipo 7 são utilizados como dados no tipo 10, que recupera a rugosidade absoluta de aproximadamente 0,5 mm.
