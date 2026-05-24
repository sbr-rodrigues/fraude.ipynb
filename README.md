# fraude.ipynb
Projeto de Machine Learning para detecção de fraudes em transações financeiras, utilizando técnicas de balanceamento de dados, diferentes algoritmos de classificação (Logística, Random Forest, XGBoost) e interpretação com SHAP
# Detecção de Fraudes em Transações

Este projeto tem como objetivo aplicar técnicas de **Machine Learning** para detectar fraudes em transações financeiras.  
Foram utilizadas diferentes modelos, métricas e técnicas de balanceamento de dados para melhorar a performance.

## 🚀 Tecnologias utilizadas
- Python 3
- Pandas, Numpy
- Scikit-learn
- Imbalanced-learn (SMOTE)
- XGBoost
- Matplotlib / Seaborn
- SHAP (interpretação de modelos)

## 📊 Etapas do projeto
1. **Exploração dos dados**  
   - Identificação do desbalanceamento entre transações normais e fraudulentas.

2. **Pré-processamento**  
   - Normalização com `StandardScaler`.  
   - Balanceamento com **undersampling** e **SMOTE**.

3. **Modelagem**  
   - Regressão Logística com Pipeline.  
   - Random Forest com ajuste de `class_weight`.  
   - XGBoost com `scale_pos_weight`.  
   - Ajuste de hiperparâmetros com `GridSearchCV`.

4. **Avaliação**  
   - Curva ROC e AUC.  
   - Curva Precision-Recall.  
   - Relatórios de classificação (precision, recall, F1-score).  
   - Ajuste de thresholds para otimizar recall.  

5. **Interpretação**  
   - Importância das variáveis com XGBoost.  
   - Explicações locais e globais com **SHAP**.

## 📈 Resultados
- Comparação entre modelos (Logística, Random Forest, XGBoost).  
- Melhor recall obtido com XGBoost ajustado.  
- Interpretação transparente das decisões com SHAP.

## 🛡️ Conclusão
O projeto mostra como combinar técnicas de **balanceamento**, **modelagem avançada** e **interpretação** para lidar com problemas reais de fraude, onde o recall é mais importante que a precisão.

---
