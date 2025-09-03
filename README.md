# تحليل بيانات معاملات البنوك وعملاء البنوك باستخدام التعلم الآلي  
# Bank Transactions & Customer Analytics using Machine Learning

---

## مقدمة (Introduction)

**العربية:**  
يهدف هذا المشروع إلى تحليل بيانات معاملات البنوك والعملاء باستخدام تقنيات علم البيانات والتعلم الآلي. تم تنظيف البيانات، واستخراج الميزات، وتصنيف العملاء إلى مجموعات متجانسة باستخدام خوارزميات التجميع (K-Means وDBSCAN)، مع الاستفادة من تقنيات التصور وتحليل المكونات الرئيسية (PCA) لفهم سلوك العملاء بشكل أفضل.

**English:**  
This project aims to analyze bank transaction and customer data using data science and machine learning techniques. The workflow includes data cleaning, feature engineering, customer segmentation using clustering algorithms (K-Means and DBSCAN), and leveraging visualization and Principal Component Analysis (PCA) to better understand customer behavior.

---

## الخطوات الرئيسية (Main Steps)

### 1. استيراد البيانات وتنظيفها  
**العربية:** تم استيراد البيانات، معالجة القيم المفقودة، وتصحيح التواريخ غير المنطقية.  
**English:** Data was imported, missing values were handled, and invalid dates were corrected.

### 2. هندسة الميزات  
**العربية:** تم استخراج ميزات جديدة مثل عمر العميل، مجموعات عمرية، متوسط الرصيد، وعدد العمليات اليومية.  
**English:** New features were engineered, such as customer age, age groups, average balance, and daily transaction counts.

### 3. التحليل الاستكشافي والتصور  
**العربية:** تم استخدام الرسوم البيانية لتحليل توزيع الجنس، العمر، الأرصدة، وأنماط العمليات.  
**English:** Visualizations were used to analyze gender, age, balances, and transaction patterns.

### 4. التجميع (Clustering)  
**العربية:**  
- تم تطبيق خوارزمية K-Means مع تحديد العدد الأمثل للمجموعات باستخدام طرق Silhouette وDavies-Bouldin وElbow.  
- تم مقارنة النتائج مع خوارزمية DBSCAN.

**English:**  
- K-Means clustering was applied, with the optimal number of clusters determined using Silhouette, Davies-Bouldin, and Elbow methods.  
- Results were compared with DBSCAN clustering.

### 5. تقليل الأبعاد وتحليل المجموعات  
**العربية:** تم استخدام PCA لتقليل الأبعاد إلى بعدين لتسهيل التصور وتحليل خصائص كل مجموعة.  
**English:** PCA was used to reduce dimensions to 2D for visualization and to analyze the characteristics of each cluster.

---

## النتائج الرئيسية (Key Results)

**العربية:**  
- تم تحديد مجموعات العملاء بناءً على سلوكهم المالي وخصائصهم الديموغرافية.
- أظهرت الرسوم البيانية والتقنيات التحليلية اختلافات واضحة بين المجموعات.
- ساعد تحليل PCA في تبسيط البيانات مع الاحتفاظ بمعظم المعلومات الهامة.

**English:**  
- Customer segments were identified based on financial behavior and demographics.
- Visualizations and analytical techniques revealed clear differences between clusters.
- PCA analysis simplified the data while retaining most of the important information.

---

## التوصيات (Recommendations)

**العربية:**  
- يمكن للبنك استخدام نتائج التجميع لتخصيص العروض التسويقية وتحسين الخدمات.
- يوصى بتحديث التحليل بشكل دوري مع البيانات الجديدة.
- يمكن تجربة تقنيات أخرى مثل t-SNE أو UMAP لمزيد من التحليل.

**English:**  
- The bank can use clustering results to personalize marketing and improve services.
- It is recommended to update the analysis regularly with new data.
- Other techniques like t-SNE or UMAP can be explored for further analysis.

---

## الخلاصة (Conclusion)

**العربية:**  
يوفر هذا المشروع إطاراً عملياً لتحليل بيانات العملاء والمعاملات البنكية، ويساعد في اتخاذ قرارات مبنية على البيانات لتحسين تجربة العملاء وزيادة الربحية.

**English:**  
This project provides a practical framework for analyzing bank customer and transaction data, supporting data-driven decisions to enhance customer experience and profitability.
