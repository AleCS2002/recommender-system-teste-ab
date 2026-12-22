# Sistema de recomendação: a nova versão aumenta a conversão de novos usuários?

Análise de um teste A/B com novos usuários da União Europeia para avaliar se um sistema de recomendação melhorado aumenta a conversão em pelo menos 10% em cada etapa. Projeto do bootcamp de Análise de Dados da TripleTen.

## Principais resultados
- O grupo B ficou **abaixo** do controle nas três etapas, e nenhuma atingiu o aumento de **10%**.
- Em página de produto, B teve **56,0%** contra **65,2%** de A (**-14,1%**, p bilateral < 0,001).
- Em carrinho (**28,1%** contra **30,4%**) e compra (**29,2%** contra **31,6%**), as diferenças não são significativas.
- A amostra final teve **2.594** usuários, abaixo dos **6.000** previstos, com grupos desbalanceados.

## Dados
| Arquivo | Conteúdo |
|---|---|
| `final_ab_participants_upd_us.csv` | Participantes, grupo e teste |
| `final_ab_new_users_upd_us.csv` | Cadastro, região e dispositivo dos novos usuários |
| `final_ab_events_upd_us.csv` | Eventos dos novos usuários |
| `ab_project_marketing_events_us.csv` | Calendário de campanhas de marketing de 2020 |

## Metodologia
1. **Tratamento:** ajuste de tipos e remoção de usuários presentes também em outro teste.
2. **Filtro:** usuários da UE e eventos até o 14º dia após a data de cadastro, inclusive.
3. **Análise exploratória:** eventos por usuário e por dia, cadastros e campanhas no período.
4. **Teste z de proporções:** H1 unilateral (B maior que A) em cada etapa, com correção de Bonferroni (α = 0,05/3 ≈ 0,0167), e verificação bilateral.

## Resultados
![Proporção de usuários por evento nos grupos A e B](images/conversao_grupos_ab.png)

Grupos: A = 1.939 usuários, B = 655.

| Etapa | A | B | Variação de B | z | p (B > A) | p bilateral |
|---|---|---|---|---|---|---|
| Página de produto | 65,2% | 56,0% | -14,1% | -4,22 | > 0,999 | < 0,001 |
| Carrinho | 30,4% | 28,1% | -7,5% | -1,11 | 0,866 | 0,269 |
| Compra | 31,6% | 29,2% | -7,8% | -1,17 | 0,880 | 0,240 |

H0 (proporções iguais) não foi rejeitada em favor de B em nenhuma etapa. Cada taxa mede os usuários que fizeram o evento, sem exigir a etapa anterior.

## Conclusão
Não implementar o novo sistema com base neste teste. Vale investigar a queda em página de produto e o registro dos eventos, e repetir o teste com a amostra planejada, grupos equilibrados e fora de períodos de campanha.

## Limitações
- Grupos pequenos e desbalanceados, com cadastros distribuídos de forma desigual no tempo.
- Parte dos usuários não teve 14 dias de observação: os eventos terminam em 29/12/2020, e não há registros em 25/12.
- A campanha de Natal e Ano Novo coincide com o fim do período, e há compras sem evento de carrinho.

## Tecnologias
Python · pandas · NumPy · SciPy · Plotly · Jupyter Notebook

## Como executar
```bash
pip install -r requirements.txt
jupyter notebook teste_ab_recomendacao.ipynb
```

## Autor
**Alexandre de Carvalho Silva** · [GitHub](https://github.com/AleCS2002)
