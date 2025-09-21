🌤️ Weather Web Application – Project Overview

Project Description:
This project is a web application built with Flask that displays the weather for any city entered by the user. The primary goal was to dockerize the application, ensuring it can run reliably in any environment. After dockerization, the container successfully exposes the app on port 8000.

📂 Main Files in the Project
1. app.py	Main Flask application handling user input and displaying weather information.
requirements.txt	Lists Python dependencies required to run the app.

2. Dockerfile	Configuration file for building the Docker container.

🐳 Dockerfile Example
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN python -m pip install --upgrade pip
RUN python -m pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["python", "app.py"]

🔧 Steps Performed

- Created a minimal Flask app for displaying weather.

- Initialized an empty requirements.txt file.

- Built the Docker image but encountered errors:

- ModuleNotFoundError: No module named 'requests'

- Similar errors for other Python packages.

- Attempted to add RUN pip install requests in Dockerfile; errors persisted.

- Discovered that empty requirements.txt and pip confusion were the root causes.

- Learned the difference between python/python3 and pip/pip3, ensuring Dockerfile uses python -m pip install.

- Tried pip freeze to generate requirements.txt, but it included unnecessary packages (e.g., cloud-init==25.1.4), increasing image size and causing errors.

- Used pipreqs to generate a minimal requirements file containing only the packages actually used (Flask, requests).

- Rebuilt the Docker image using --no-cache and verified packages were installed inside the container.

- Successfully ran the container exposing the app on port 8000.

💡 Lessons Learned / Troubleshooting

- Always fill requirements.txt with required packages before building Docker images.

- Use python -m pip install in Dockerfile instead of pip or pip3 for consistent installation.

- Use virtual environments locally to avoid system/global package conflicts.

- pip freeze may include unnecessary packages; pipreqs generates a minimal requirements file based on actual imports.

- Docker caches layers; use --no-cache to ensure fresh installs.

- Verify package installation inside the container with python -m pip show <package>.

🔗 References

Flask Documentation: https://flask.palletsprojects.com/

Docker Documentation: https://docs.docker.com/

pipreqs: https://github.com/bndr/pipreqs
