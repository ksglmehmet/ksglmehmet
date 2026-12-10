<p align="center">
  <img src="assets/header.svg" width="100%" alt="Terminal: whoami → Mehmet Akif Kösoğlu, Data Engineering · DWH · LLM. Building llm-wiki-kit, natural-gas-meter-reading and token-watch.">
</p>

<p align="center">
  <a href="https://linkedin.com/in/makkos"><img src="https://img.shields.io/badge/LinkedIn-makkos-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/based_in-Ankara%2C_T%C3%BCrkiye-30363d?style=flat-square" alt="Based in Ankara, Türkiye">
  <img src="https://img.shields.io/badge/focus-SAP_%E2%86%92_DWH_%E2%86%92_AI-7ee787?style=flat-square" alt="Focus: SAP to DWH to AI">
</p>

I move data **from SAP into an open-source data warehouse** and put it to work: ETL pipelines, SQL,
dashboards, and now LLMs and computer vision running on our own hardware.

## 🧭 What I do

| | Area | In practice |
|:-:|---|---|
| 🏭 | **SAP data** | SAP IS-U, SAP CRM and SAP BW as sources; table extraction over RFC, full and delta loads. |
| 🔄 | **ETL** | Pentaho Data Integration: jobs and transformations, Pentaho Server scheduling, staging and bulk loads. |
| 🗄️ | **DWH & SQL** | PostgreSQL data warehouse and data lake: modelling, upserts, de-duplication with window functions, tuning and maintenance. |
| 📊 | **BI** | Apache Superset and Power BI dashboards on top of the warehouse. |
| 🤖 | **LLM usage** | On-prem LLM serving, gateways and chat UIs; agent-maintained knowledge bases; monitoring with Prometheus and Grafana. |
| 👁️ | **Computer vision** | YOLO object detection and digit OCR, served as a FastAPI service in Docker. |

## 🔭 Now building

| | Project | What it does |
|:-:|---|---|
| 🧠 | **[llm-wiki-kit](https://github.com/ksglmehmet/llm-wiki-kit)** | A starter kit for a *compounding* Markdown wiki that LLM agents write and maintain, after Karpathy's LLM Wiki idea. Schema, deterministic scripts, agent prompts, lint and a security policy. |
| 🔢 | **[natural-gas-meter-reading](https://github.com/ksglmehmet/natural-gas-meter-reading)** | Reads the index of a mechanical gas meter from a photo. YOLO finds the digit drum, colour finds the red decimals, an OCR model reads the digits: **93.8 %** exact on field photos. |
| 📡 | **[token-watch](https://github.com/ksglmehmet/token-watch)** | Watch live which notes a coding agent actually opens in your vault, and what that turn cost in tokens. One `docker compose up`. |

## 🧪 In the home lab

An on-prem LLM stack on a consumer GPU, built step by step with a security review at every step:

```text
  users ──► Open WebUI ──► LiteLLM gateway ──► llama.cpp (Vulkan)
                           keys · budgets       4B model · 40K context · q8_0 KV cache
```

- KV-cache quantization (q8_0) freed about 1 GB of VRAM, so a 4B model runs at its full 40,960-token context.
- Compared 23 inference engines (llama.cpp, vLLM, SGLang, …) and 7 LLM gateways for a team-scale rollout.

## 🧰 Toolbox

![SAP](https://img.shields.io/badge/SAP_IS--U_·_CRM_·_BW-0FAAFF?style=flat-square&logo=sap&logoColor=white)
![Pentaho](https://img.shields.io/badge/Pentaho_ETL-1C4E80?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square)
![DWH](https://img.shields.io/badge/Data_Warehouse-2F4F4F?style=flat-square)
![Superset](https://img.shields.io/badge/Apache_Superset-20A6C9?style=flat-square&logo=apachesuperset&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![LLM](https://img.shields.io/badge/LLM_usage-8A63D2?style=flat-square)
![YOLO](https://img.shields.io/badge/YOLO-111F68?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-333333?style=flat-square&logo=linux&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05033?style=flat-square&logo=git&logoColor=white)

## 📐 How I work

- **Write it down once.** Knowledge goes into a wiki and compounds; the next question starts from there.
- **Measure, then claim.** Numbers in a README come from a run, not from a hunch.
- **Unsure → no answer.** A missing value is cheaper than a wrong one.
- **Secure by default.** Every release gets a security review; secrets never enter a repo.

## 🌱 Earlier work

Web scraping and automation with Selenium, a RAG chatbot, regression on real-estate data, small API and
OOP exercises. All in [repositories](https://github.com/ksglmehmet?tab=repositories).

<details>
<summary>🇹🇷 Türkçe</summary>

<br>

**SAP'den açık kaynak veri ambarına** veri taşıyor ve onu işe koşuyorum: ETL hatları, SQL, raporlama
ve artık kendi donanımımızda çalışan LLM'ler ile görüntü işleme.

- **SAP verisi:** SAP IS-U, SAP CRM, SAP BW kaynakları; RFC ile tablo çekme, tam ve delta yükleme.
- **ETL:** Pentaho Data Integration; job ve transformation'lar, Pentaho Server zamanlaması.
- **DWH ve SQL:** PostgreSQL veri ambarı ve data lake; modelleme, upsert, tekilleştirme, bakım.
- **BI:** Apache Superset ve Power BI.
- **LLM kullanımı:** Şirket içi LLM sunumu, gateway, sohbet arayüzü, ajanların yazdığı bilgi tabanları.
- **Projeler:** llm-wiki-kit, natural-gas-meter-reading, token-watch.

</details>
