# Apache Airflow – Mastercard Stock Data Pipeline

## Project Overview
This project demonstrates the use of **Apache Airflow** to automate and orchestrate data workflows using Mastercard stock market data.

The project focuses on workflow scheduling, task dependencies, data processing, and pipeline automation using Apache Airflow.

## Technologies Used
- Python
- Apache Airflow
- Pandas
- CSV
- DAG (Directed Acyclic Graph)

## Project Objectives
- Understand Apache Airflow and workflow orchestration.
- Create and execute Airflow DAGs.
- Automate data pipeline tasks.
- Implement task dependencies and scheduling.
- Work with Mastercard stock market data.

## Key Concepts Implemented
- Airflow DAG creation
- Task scheduling and execution
- Task dependencies
- Data processing
- Window-based data operations
- Airflow Variables

## Dataset
The project uses Mastercard stock market data stored in a CSV file (`Mastercard_stock.csv`).

## Project Structure
```text
ApacheAirflow-Mastercard/
│
├── dags/
│   └── mastercard_dag.py
│
├── data/
│   └── Mastercard_stock.csv
│
├── README.md
└── requirements.txt
```

*Note: Update the folder structure according to your actual project files.*

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/sumayajitroy/ApacheAirflow-Mastercard.git
```

2. Navigate to the project directory:

```bash
cd ApacheAirflow-Mastercard
```

3. Install the required dependencies:

```bash
pip install -r requirements.txt
```

4. Set up Apache Airflow.

5. Place the DAG file in your Airflow DAGs folder.

6. Start the Airflow services and trigger the DAG.

## Learning Outcomes
- Practical understanding of Apache Airflow.
- Experience in building automated data workflows.
- Understanding DAGs, scheduling, and task orchestration.
- Hands-on experience with stock market data processing.

## Author
**Sumayajit Roy**

GitHub: [@sumayajitroy](https://github.com/sumayajitroy)
