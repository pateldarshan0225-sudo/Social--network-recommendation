# 🌐 Social Network Recommendation System

A Python-based mini social network project that loads user data, cleans it, and provides smart recommendations — both for **friends** and **pages** — using mutual connection logic.

---

## 📁 Project Structure

```
├── data1.json          # Small sample dataset (raw)
├── data2.json          # Another sample dataset (raw, with duplicates/noise)
├── cleaned_data2.json  # Cleaned version of data2.json
├── massive_data.json   # Large dataset with 30 users and 27 pages
├── cod1.ipynb          # Load and display data
├── cod2.ipynb          # Data cleaning pipeline
├── cod3.ipynb          # Friend recommendation engine
├── cod4.ipynb          # Page recommendation engine
└── README.md           # Project documentation
```

---

## 📓 Notebooks Overview

### `cod1.ipynb` — Data Loader & Display
- Loads `data1.json` using a custom `load_data()` function
- Displays all users with their friends and liked pages
- Displays all available pages

### `cod2.ipynb` — Data Cleaning
- Removes users with empty names
- Removes duplicate friends from friend lists
- Filters out users with no friends and no liked pages
- Removes duplicate pages
- Saves cleaned output to `cleaned_data2.json`

### `cod3.ipynb` — Friend Recommendations ("People You May Know")
- Takes a **User ID** as input
- Finds friends-of-friends who are not already connected
- Ranks suggestions by number of mutual friends
- Tested on `massive_data.json`

**Example Output:**
```
Enter User ID : 15
People You May Know for User 15 : [19, 7, 10, 11, 14, 18, 22, 23, 4, 12, 27]
```

### `cod4.ipynb` — Page Recommendations ("Pages You Might Like")
- Takes a **User ID** as input
- Finds pages liked by users who share common pages with the target user
- Ranks page suggestions by relevance score
- Tested on `massive_data.json`

**Example Output:**
```
Enter User ID : 15
Pages You Might Like for User 15: [101, 102, 103, 104, 105, ...]
```

---

## 📊 Dataset Format

### Users
```json
{
  "id": 1,
  "name": "Amit",
  "friends": [2, 3],
  "liked_pages": [101]
}
```

### Pages
```json
{
  "id": 101,
  "name": "Python Developers"
}
```

---

## ⚙️ How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/social-network-recommendation.git
   cd social-network-recommendation
   ```

2. **Install Jupyter Notebook**
   ```bash
   pip install notebook
   ```

3. **Launch Jupyter**
   ```bash
   jupyter notebook
   ```

4. **Run notebooks in order:**
   - `cod1.ipynb` → View the data
   - `cod2.ipynb` → Clean the data
   - `cod3.ipynb` → Get friend suggestions
   - `cod4.ipynb` → Get page suggestions

---

## 🧠 Algorithms Used

| Feature | Logic |
|---|---|
| Friend Recommendation | Friends-of-friends with mutual count ranking |
| Page Recommendation | Shared page overlap scoring across users |
| Data Cleaning | Deduplication + empty field filtering |

---

## 🛠️ Technologies Used

- **Python 3.13**
- **Jupyter Notebook**
- **JSON** (for data storage)
- No external libraries required (only built-in `json` module)

---

## 👨‍💻 Author

> Made with pateldarshan0225-sudo (Darshan Patel) as a learning project on social network graphs and recommendation systems.
