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
