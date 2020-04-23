# Overview

The MLPDA backend provides the application's authentication and prediction services and exposes them to the frontend via a REST API. The backend of application the is powered by Django, a popular Python web application framework. The API was built using the Django REST Framework. The backend makes predictions using a Convolutional Neural Network built with Tensorflow. Implementation details are best understood with some knowledge of these technologies.

# Core Functionality

The backend itself provides two main functionalities that it uses to respond to API requests: authentication and prediction. The backend stores `User` models (defined in `models.py`) in the database and uses them for authentication. The `User` model is defined as the model used for authentication in `settings.py`. 

For prediction, the backend uses the `Prediction` module. Predictions are made by calling the `predict_from_image` function, which calls the included, trained model from the `MachineLearning` directory.

### Extending the `User` Model

It is perfectly normal to extend the user model to include additional employee details as necessary, although this may introduce faults into the system. To add additional fields to the `User` model, simply add them in `models.py`. This must be done before starting the Docker container. Restarting will destroy all current data. Consult Django documentation for available field types.

# API


### `auth` Endpoint

The `auth` endpoint accepts only `POST` requests. Each request should have a `username` and `password` field with the username and password for the user that is attempting authorization. If successful, the response body will contain a token that must be stored for the duration of the session and used in any calls to the `auth` endpoint.

### `predict` Endpoint

The `predict` endpoint accepts only `POST` requests. Each request should include a field `file` in the request body and the token received from the `auth` endpoint in the authorization header. The response body contains the probability that the patient has pneumonia.
