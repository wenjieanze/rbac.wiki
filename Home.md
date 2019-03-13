
yum -y install python-pip  MySQL-python
pip install --upgrade pip
pip install django

python manage.py makemigrations 
python manage.py migrate