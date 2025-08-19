# 🩺 Classificação de Massas Mamográficas com Machine Learning

## 📌 Contexto

Este projeto foi desenvolvido no contexto da disciplina de **Machine Learning**, com o objetivo de aplicar e comparar diferentes algoritmos de aprendizado supervisionado no **dataset Mammographic Masses**.
O problema tratado é de **classificação binária**: prever se uma massa mamária é **benigna ou maligna**, a partir de atributos clínicos e radiológicos.

## 🎯 Objetivo

* Aplicar e avaliar o desempenho de diferentes algoritmos de classificação.
* Comparar os resultados obtidos entre os modelos.
* Identificar o modelo com **melhor desempenho** para o problema proposto.

## 🛠️ Metodologia

1. **Pré-processamento**

   * Tratamento de valores faltantes.
   * Padronização dos atributos numéricos.
   * Separação das variáveis preditoras (X) e variável alvo (y).


3. **Modelos testados**

   * Decision Tree
   * Random Forest
   * Support Vector Machine (SVM)
   * K-Nearest Neighbors (KNN)
   * Naive Bayes
   * Support Vector Classification (SVC) com diferentes kernels: linear, poly, rbf, sigmoid
   * Logistic Regression
   * Neural Network (MLP)

## 📊 Resultados

| Modelo              | Acurácia Média | Observações                                                          |
| ------------------- | -------------- | -------------------------------------------------------------------- |
| Decision Tree       | 75%            | Simples, mas sujeito a overfitting.                                  |
| Random Forest       | 75%            | Melhor que a árvore individual, bom equilíbrio viés-variância.       |
| KNN                 | 81%            | Depende fortemente da escolha de K.                                  |
| Naive Bayes         | 80%            | Rápido, mas pressupõe independência entre atributos.                 |
| SVM                 | 80%            | Bom desempenho em datasets menores, mas sensível a hiperparâmetros.  |
| Logistic Regression | 79%            | Base sólida para classificação binária.                              |
| Neural Network      | 80%            | Requer mais poder computacional, mas obteve resultados competitivos. |
---
## 📊 Resultados Obtidos com SVC

### 🔹 Support Vector Machine (SVC)

| Kernel      | Acurácia |
|-------------|----------|
| Linear      | **0.7928** |
| Polinomial  | 0.7883 |
| RBF         | **0.8018** ✅ |
| Sigmoid     | 0.2838 ❌ |

➡️ O kernel **RBF** apresentou o melhor desempenho entre os modelos SVM.  
➡️ O kernel **Sigmoid** teve desempenho significativamente inferior, indicando baixa adequação ao problema.

## 🏆 Conclusão

Após a comparação, o modelo que apresentou o **melhor desempenho** foi:

➡️ **KNN com K = 14** com **acurácia de 81%**.

Esse resultado pode ser explicado por:

* Sua capacidade de lidar melhor com as características do dataset.
* Boa generalização mesmo em validação cruzada.
* Robustez frente a variações nos dados.
---
* o SVM linear e a rede neural não ficaram atrás, alcançando quase 0.80.
* talvez modelos baseados em arvores não sirvam, já que tiveram um desempenho inferior a 75%

* tudo isso sugere que um dataset com uma separabilidade boa conseguem capturar muito bem quando sao baseados em distancia (SVM e KNN)
* modelos de árvore podem nao estar generalizando tão bem, talvez por causa do tamanho e natureza discreta das variáveis
---

⚙️ **Tecnologias utilizadas**:

* Python
* Scikit-learn
* Pandas / NumPy
* Matplotlib / Seaborn

---

- ✍️ Autor: **Hian Stafford**
- 📩 **Email**: hian.correa@gmail.com
```text
  /\_/\  
 ( -.- ) 
  > ^ < 
```
