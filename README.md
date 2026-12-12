# deteccao-fraude-cartao
Um projeto com modelos para treinar a detecção de fraudes em transações reais de cartão de crédito

## 1. O problema
Nesse projeto eu trabalhei com transações reais de cartão de crédito, para descobrir quais são fraude.

O maior desafio é o desbalanceamento: 99,82% das transações são normais e só 0,17% são fraude.

Por isso a acurácia engana. Um modelo que fala "nunca é fraude" acerta 99,8% e não serve para nada. Por isso eu avaliei olhando só para a classe de fraude (1):
- **Recall:** quantas fraudes reais eu consegui pegar
- **Precisão:** de tudo que eu marquei como fraude, quanto era fraude de verdade
- **F!:** equilíbrio entre os dois


## 2. O que eu fiz na preparação
- Carreguei o dataset direto pelo link com pd.read_csv
- Criei Amount_log com np.log1p, porque o valor das compras varia muito
- Separei treino (80%) e teste (20%) com stratify=y, para manter os 0,17% de fraude nos dois
- Usei StandardScaler dentro de um Pipeline junto com o modelo
