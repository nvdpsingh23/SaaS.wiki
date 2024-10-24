# Group 10

	•	Jathin Kalyanam - ql7229
	•	Navdeep Singh - eh8100
	•	Sree Vardhan Reddy Aerva - ie3497

# Wiki Pages

	1.	App
	2.	Demonstration
	3.	Explanation
	4.	State of System
        5. Google Cloud Run Console


## 1. App

This section provides a direct link to the deployed application:

Link to Deployed Application: [App Link](https://saas-project-990076805886.us-central1.run.app/)

You can access and test the application by following this link.

## 2. Demonstration

Upload Form:

Below is a screenshot of the form where users can upload an image for analysis:
<img width="720" alt="Screenshot 2024-10-24 at 10 30 29 AM" src="https://github.com/user-attachments/assets/e8d30bad-5ebf-4318-ae55-94e9185363b6">



Pictures Used:

![flower](https://github.com/user-attachments/assets/3ee0dcd4-0b7c-4fed-b3c6-35e46f24279e)
Flower.jpeg

![traffic](https://github.com/user-attachments/assets/c5d96f02-6445-4121-ad9d-ab32345d2a08)
Traffic.jpeg

![view](https://github.com/user-attachments/assets/880e32eb-3f4d-4370-b8c7-da76b5838c7f)
View.jpeg



Results:

After uploading the image, the results are displayed as a list:
<img width="720" alt="Screenshot 2024-10-24 at 10 31 35 AM" src="https://github.com/user-attachments/assets/31190578-033f-43da-a2ad-de3dd617e12a">
<img width="720" alt="Screenshot 2024-10-24 at 10 32 08 AM" src="https://github.com/user-attachments/assets/21a8bd04-b2ea-4437-954f-44462f46bc80">
<img width="720" alt="Screenshot 2024-10-24 at 10 32 24 AM" src="https://github.com/user-attachments/assets/b15a3d10-d091-4d2c-9005-99a3878656e1">





## 3. Explanation

This section explains the code, the workflow, and how we deployed the application.

1. Frontend (HTML Form)

The frontend consists of a simple HTML form that allows users to upload an image. It uses enctype="multipart/form-data" to properly send image data to the server. This setup ensures that the file is correctly encoded and transmitted as part of the HTTP request.


<img width="720" alt="Screenshot 2024-10-24 at 10 30 29 AM" src="https://github.com/user-attachments/assets/5dd7fd90-3822-4f8f-b638-bf9e2522d13e">

2. Backend (NodeJS + Express)

The backend handles the server-side logic, which includes:

	•	Image Upload: The server receives the image uploaded by the user.
	•	Image Analysis: The application utilizes the Google Cloud Vision API to analyze the uploaded image. This powerful API offers a range of image analysis capabilities, including:
	•	Label Detection: Identifies objects and entities within the image.
	•	Face Detection: Detects human faces and can provide details such as emotional expressions.
	•	Optical Character Recognition (OCR): Recognizes and extracts text from images.
By leveraging these features, the application can quickly deliver valuable insights about the user’s uploaded images, enhancing the user experience.
	•	Response Generation: After processing the image, the server returns a list of results as an HTML response, which the frontend displays to the user.

3. API Setup

To set up the Google Cloud Vision API:

	•	API Enablement: Enabled the required APIs, including the Google Cloud Vision API, in the Google Cloud Developer Console.
	•	Service Account Creation: Created a service account and downloaded the credentials JSON file, which is essential for authenticating API requests.
	•	Authentication: Utilized these credentials to authenticate when making API requests from the server, ensuring secure communication with Google Cloud services.

4. Deployment

The application was deployed using the following steps:

	1.	Created an app.yaml file to configure deployment settings.
	2.	Executed Google Cloud SDK commands to deploy the application:

gcloud auth login
gcloud config set project YOUR_PROJECT_ID
gcloud app deploy


## 4. State of System

Current Status:

	•	The application is fully functional. Users can upload images, and the system interacts with the API to return results.

## 5. Google Cloud Run Console
<img width="1470" alt="Screenshot 2024-10-24 at 10 38 16 AM" src="https://github.com/user-attachments/assets/cac07e31-92f3-4a85-8cd1-107ee694f289">

![WhatsApp Image 2024-10-24 at 10 36 43](https://github.com/user-attachments/assets/c710bbcb-7f34-4478-a10f-f4062edd21f0)
