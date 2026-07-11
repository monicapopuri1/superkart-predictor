
# Use a lightweight Python image
FROM python:3.9-slim-buster

# Set the working directory in the container
WORKDIR /app

# Copy the requirements file into the container at /app
COPY requirements.txt .

# Install any needed packages specified in requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

# Copy the saved model into the container at /app
# Assuming your model filename is 'random_forest_regressor_model.joblib'
COPY random_forest_regressor_model.joblib .

# Expose the port your application will run on (if it's a web service)
# EXPOSE 8000

# Command to run the application (e.g., a Flask/FastAPI app)
# CMD ["python", "app.py"]

# Placeholder for further customization
