# Laser Beam Waist Characterization 🎯🔦

Repositório dedicado à análise e modelação da propagação de feixes laser. O objetivo principal é a determinação precisa da **cintura do feixe (beam waist)** e da posição do foco ($z_0$).

## 📝 Descrição do Projeto
A medição da cintura de um feixe é crítica em experiências de ótica não linear e fototérmica. Este script processa as medidas de intensidade/diâmetro ao longo do eixo de propagação e aplica um ajuste parabólico para identificar os parâmetros de propagação do feixe.

## 🧬 Metodologia Técnica
- **Modelação Matemática:** Utilização de equações de propagação de feixes Gaussianos.
- **Otimização:** Localização automática do ponto de cintura mínima através de regressão.
- **Gráficos de Ajuste:** Comparação visual entre os dados experimentais e o modelo teórico.

## 💻 Como Utilizar
O notebook `Plot_medida_cintura_de_feixe_lente_15cm.ipynb` aceita dados de posição ($z$) e diâmetro, retornando:
1. O valor de $z_0$ (mínimo da parábola).
2. Os coeficientes de ajuste para validação da qualidade dos dados.

## 🛠️ Bibliotecas Utilizadas
- `numpy`
- `matplotlib`
- `scipy`
