# Chiamin's Python Learning Portfolio

Hello! I am Chiamin. I am interested in biology, animals, science, new scientific knowledge, and learning how Python can help us understand data.

## My First Python Data Story

**Topic:** Nobel Prize Laureates 1901–2026 Demographics

### 1. My Question
- 得主的平均獲獎年齡是多少、大多集中在幾歲？
- 不同獎項領域的獲獎年齡有明顯差異嗎？

### 2. My Dataset
- 歷年得獎者的年紀
- 歷年得獎者的領域
- Source: Kaggle
- Dataset: [`nobel_prize_laureates_1901_2026.csv`](data/nobel_prize_laureates_1901_2026.csv)

### 3. Python Tools I Used
I completed the analysis in Google Colab using Python, `pandas`, and `matplotlib`.

Example code:
```python
import matplotlib.pyplot as plt
import pandas as pd
from google.colab import files

# 上傳 nobel_prize_laureates_1901_2026.csv
uploaded = files.upload()
file_name = list(uploaded.keys())[0]
df = pd.read_csv(file_name)

print("總資料筆數：", len(df))
print("欄位名稱：", df.columns.tolist())
df.head(3)
```

### 4. My Results

#### 圖表一：整體獲獎年齡分布
![Distribution of Nobel Laureates' Age at Award](images/figure1_age_distribution.png)

- **整體平均與集中區間：** 全部紀錄的平均獲獎年齡為 **58.8 歲**，大多數得主集中在 **50 至 75 歲**之間，其中以 **60 歲前後**的人數最多（單一區間超過 150 人）。這顯示頂尖學術研究或長期貢獻通常需要數十年的累積才獲得肯定。
- **異常值發現（`0` 歲柱狀）：** 圖表最左側在 `0` 歲附近出現約 **31 筆**資料。這並非嬰兒獲獎，而是因為諾貝爾和平獎曾頒發給 **31 個機構或組織**（例如紅十字國際委員會），這些組織在資料集中的年齡欄位被填為 `0`。

#### 圖表二：各獎項領域平均獲獎年齡
![Average Age of Nobel Laureates by Category](images/figure2_avg_age_by_category.png)

- **最年長領域 — 經濟學（67.2 歲）與文學（65.0 歲）：** 經濟學理論的影響力往往需要很長時間驗證，且該獎項於 1968 年才設立；文學獎則多表彰作家一生的創作累積，因此平均年齡最高。
- **自然科學領域 — 化學（59.5 歲）、生理學或醫學（59.0 歲）、物理學（57.8 歲）：** 三大科學獎項的平均獲獎年齡非常接近，皆落在 **58 至 60 歲**左右。
- **最年輕領域 — 和平獎（47.9 歲）：** 即使不考慮年輕人權倡議者（如馬拉拉），由於和平獎包含 31 個年齡記為 `0` 的機構得主，也進一步拉低了該領域的平均值。

### 5. Three Pieces of Code I Can Explain

1. **`df_age = df.dropna(subset=["age_num", cat_col]).copy()`**  
   過濾掉沒有年齡資料的紀錄，確保後續計算平均年齡時不會出錯。
2. **`df_age.groupby(cat_col)["age_num"].mean()`**  
   把所有得主依照獎項領域（物理、化學、醫學、文學、和平、經濟）分組，分別算出每個領域的平均獲獎年齡。
3. **`plt.axvline(mean_age, color="#e53e3e", linestyle="--")`**  
   在年齡分布直方圖上畫出一條紅色垂直虛線，標示出整體平均獲獎年齡的位置，讓讀者一眼看出平均水準與整體分布的關係。

### 6. How I Used Generative AI
I used generative AI as a learning assistant. When I encounter problems, I turn to AI for help and use it to convert files into application specification documents.

### 7. What I Learned
Through this project, I learned how to:
- Store and read data with Python
- Use a pandas DataFrame
- Select a column
- Calculate an average
- Create a histogram and horizontal bar chart
- Explain my own Python code
- Upload my project to GitHub
- Write a project page using Markdown

### 📓 My Colab Notebook
The submitted notebook is available here:
- GitHub File: [`0153B031期末作業.ipynb`](notebook/0153B031期末作業.ipynb)
- Google Colab: [Open in Colab](https://colab.research.google.com/drive/1G5F_o4em5VLNanqS9cNgmhtUrMjB0BcH?usp=sharing)

### 🎬 Project Demo Video
- Video File: [`video/project_demo.mp4`](video/project_demo.mp4)

### About Me
I am a first-year bioscience student. This is my first Python data-analysis project. Thank you for watching.

*Introduction to Python - Final Project - 2026*
