# Diplom_3  
**Автотесты для проверки веб-приложения Stellar Burgers**  

---

### 1. Клонируй репозиторий и установи зависимости  
```bash
git clone 
cd Diplom_3
python -m venv venv
source venv/bin/activate  # Linux/MacOS
venv\Scripts\activate     # Windows
pip install -r requirements.txt

# Все тесты
pytest tests/ -v --alluredir=reports/allure

# Только тесты восстановления пароля
pytest -m restore_password --alluredir=reports/allure

# Запуск с очисткой кеша (если тесты не обнаруживаются)
pytest --cache-clear && rm -rf .pytest_cache/