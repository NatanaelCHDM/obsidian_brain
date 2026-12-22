

- [ ] Présentation du projet
- [ ] Cahier des charges
- [ ] Notes de cadrages
- [ ] Liste des livrables



Environnement
- install vs code (IDE)
- install git
- intall python 3.13
	- microsoft store


on commence par faire un pull
1. on va dans
	1. neural/backend


- neural/backend
pip install -r requirements.txt
.\.venv\Scripts\Activate.ps1
pip install fastapi "uvicorn[standard]" mne numpy
python -m venv .venv


- neural/frontend
pip install -r requirements.txt
.\.venv\Scripts\Activate.ps1
pip install fastapi "uvicorn[standard]" mne numpy
pip install pyside6
pip install pyqtgraph
python -m app.main



- cd ./backend
	- .\setup.bat
- cd ./neurales-web
	 - .\setup-fixed.bat
	 - npm run dev
