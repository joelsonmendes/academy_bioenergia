# Validação da calculadora fotovoltaica

A Calculadora FV estima a potência por energia. **Detalhar projeto** transfere as premissas para a memória elétrica. O relatório carrega os avisos, inclusive quando há arranjo incompatível ou dados pendentes. Alterar seção, temperatura, inversor ou número de strings exige conferir o resultado novamente. Dados de exemplo são fictícios.

## Casos de referência

| Modo | Entradas principais | Verificação independente |
| --- | --- | --- |
| On-grid | 540 kWh/30 dias, 4,5 HSP, PR de 80%, módulos de 550 Wp | 18 ÷ (4,5 × 0,80) = 5,00 kWp. Dez módulos somam 5,50 kWp e resultam em 594 kWh estimados no período. Um inversor limitado a 5,40 kWp não admite esse arranjo. |
| Off-grid | 6 kWh/dia, 4 HSP, PR de 80%, inversor de 90%, eficiência do ciclo de 90% | 6 ÷ (4 × 0,8 × 0,9 × 0,9) ≈ 2,31 kWp. Com dois dias de autonomia, DoD de 80% e 96% de eficiência de descarga, 12 ÷ (0,8 × 0,96 × 0,9) ≈ 17,36 kWh nominais antes do arredondamento. |
| Híbrido | 450 kWh/30 dias e 3,2 kWh/dia de cargas críticas. Saída EPS de 1,5 kVA em 127 V, circuito de dois fios | A meta FV é de 15 kWh/dia. A bateria para um dia equivalente, DoD de 80%, descarga de 95% e inversor de 94% requer cerca de 4,48 kWh nominais. A corrente de referência do circuito EPS é 1500 ÷ 127 ≈ 11,81 A. O teste rejeita disjuntor de 10 A para esse caso. |

Testes de regressão também cobrem janela MPPT a quente após a queda no cabo, Voc no limite à temperatura mínima, potência CC, Icc e capacidade de interrupção do disjuntor CA, área disponível, limites de tensão e associação do BMS e capacidade em kVA da saída autônoma. Execute `npm run build`, `npm run typecheck` e `npm test`.

## Verificações de projeto e de campo

1. Confirmar faturas e cargas medidas, meses críticos, local, área líquida, inclinação, azimute, obstáculos e temperatura. Usar HSP no plano adotado. PR precisa representar as perdas pertinentes ao modo. No off-grid, as eficiências do inversor e do ciclo entram separadamente.
2. Conferir os modelos exatos no datasheet, limites por MPPT, tensão máxima, curto-circuito por entrada, partida e clipping. A sugestão automática considera strings iguais e MPPTs com limites iguais. Arranjos com telhados e entradas diferentes exigem verificação por MPPT.
3. Verificar as fichas e o método de instalação dos cabos. A estimativa CA/EPS considera cobre e parcela resistiva. Conferir impedância completa quando pertinente, queda total, corrente de falta mínima e máxima, tempos de atuação, seletividade, coordenação, seccionamento, proteções CC/CA, DPS/DR, aterramento e equipotencialização.
4. No off-grid e híbrido, simular consumo e geração em série horária para verificar SOC, autonomia, recarga e energia não atendida. Avaliar pico e duração de partida, limites reais de carga/descarga, envelhecimento e temperatura, conexões, proteção individual dos ramais e do banco, comunicação BMS e fonte auxiliar. A saída EPS modelada é de dois fios e exige verificar transferência, neutro e proteção em modo isolado.
5. Para conexão à rede, conferir condições de acesso, padrão de entrada, anti-ilhamento e documentação da distribuidora. Preparar unifilar executivo e registro de responsabilidade aplicável. Validar a instalação com inspeções, ensaios e comissionamento.

A referência de corrente para o cabo da string adotada é conservadora para a topologia simples modelada. Ela aparece separada do Isc verificado no MPPT. Em modo de cabo manual, usar resistência e capacidade da seção específica escolhida sem extrapolar uma seção diferente.

## Referências consultáveis

- [INPE/LABREN • recurso solar e Atlas Brasileiro de Energia Solar](https://www.gov.br/inpe/pt-br/area-conhecimento/posgraduacao/cst/laboratorios/laboratorio-de-modelagem-e-estudos-de-recursos-renovaveis-de-energia-labren)
- [COBEI • escopo ABNT NBR 16690](https://cobei.org.br/noticias/abnt-nbr-166902019-instalacoes-eletricas-de-arranjos-fotovoltaicos-requisitos-de-projeto/)
- [Revista Potência • exemplos de corrente de projeto de séries FV](https://revistapotencia.com.br/wp-content/uploads/2020/07/Revista-Pot%C3%AAncia-Ed174-Web.pdf#page=48)
- [SEIAPI/PPA • diretrizes de sistemas off-grid e híbridos](https://www.seiapi.com/wp-content/uploads/2025/11/SEIAPI-PPA-Off-Grid-PV-Power-Systems-Design-Guidelines-V3-ASNZS-Version-September-2025-1911.pdf)
- [ANEEL • PRODIST, Módulo 3](https://www.gov.br/aneel/pt-br/centrais-de-conteudos/procedimentos-regulatorios/prodist)
- [Energisa • NDU 013 e demais normas técnicas](https://www.energisa.com.br/normas-tecnicas)
