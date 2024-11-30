## Installation and configuration

1. Clone the repository
```
git clone https://github.com/KikyoBRV/BookStoreManagement.git
```
2. Change directory to BookStoreManagement
```
cd BookStoreManagement
```
3. Create virtual environment
```
python -m venv venv
```
4. Activate virtual environment
    On MacOS or Linux:
    ```
    . venv/bin/activate
    ```
    On Windows:
    ```
    venv\Scripts\activate
    ```
5. Create .env file that copy content from sample.env
```
copy sample.env .env
```
6. Set Up the Secret Key (But this part is not necessary cause I try using what in sample.env is work too)
 - 6.1 open cmd then type "python"
```
python
```
 - 6.2 copy this line and place it in cmd
```
from django.core.management.utils import get_random_secret_key
```
 - 6.3 After that place this one in cmd
```
print(get_random_secret_key())
```
 - 6.4 Now you will get the secret key, copy it and replace value of "SECRET_KEY" in .env

7. Open Docker Desktop then create docker compose using this command
```
docker-compose down -v  
docker-compose up --build

```
8. Open your web browser and go to this
```
http://127.0.0.1:8000/
```


