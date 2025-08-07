# Job Segmentation with LLM (LangChain + Mistral)

This project uses LangChain and Mistral to segment clients based on their job titles from a credit card transaction dataset. It intelligently classifies raw job titles into one of 15 predefined categories like IT, Healthcare, Finance, etc., for downstream customer persona analysis and fraud detection tasks.

## 🔧 Techniques Used

- LangChain Prompt Templates
- Mistral Model via Ollama
- JSON-based job mapping
- Job group creation and validation

## 🧠 Objective

To automate job title segmentation using an LLM when predefined mapping fails, enabling large-scale customer persona tagging and behavioral insights.

## 📁 Files Included

- `job_segmentation_llm.ipynb`: The main notebook showing logic, classification, and output
- `Jobs_Final.json`: The final mapping file used for segmentation

## 🚫 Data Notice

⚠️ The actual transaction dataset (`credit_card_transactions.csv`) used in this project is **not shared** due to confidentiality. To run the notebook, you can create a simple CSV with a `job` column as input.

## ✅ Example job groups

- IT
- Healthcare
- Admin
- Education
- Law
- Other (fallback for unknowns)

## 📌 Future Additions

- Add clustering-based persona detection
- Visualizations for segment distribution
- Exportable report or dashboard

---

