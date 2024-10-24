Group 10

	•	Jathin Kalyanam - ql7229
	•	Navdeep Singh - eh8100
	•	Sree Vardhan Reddy Aerva - ie3497

Wiki Pages

	1.	App
	2.	Demonstration
	3.	Explanation
	4.	State of System

1. App

This section provides a direct link to the deployed application:

Link to Deployed Application: https://qwiklabs-gcp-00-edd6a845c28.uw.r.appspot.com

You can access and test the application by following this link.

2. Demonstration

Upload Form:

Below is a screenshot of the form where users can upload an image for analysis:

<img width="746" alt="Screenshot 2024-10-24 at 2 48 29 AM" src="https://github.com/user-attachments/assets/97935eb0-5fde-46f2-8280-9ff11be500be">

Pictures Used:
![flower](https://github.com/user-attachments/assets/3ee0dcd4-0b7c-4fed-b3c6-35e46f24279e)
![traffic](https://github.com/user-attachments/assets/c5d96f02-6445-4121-ad9d-ab32345d2a08)
![view](https://github.com/user-attachments/assets/880e32eb-3f4d-4370-b8c7-da76b5838c7f)


Results:

After uploading the image, the results are displayed as a list:

<img width="826" alt="Screenshot 2024-10-24 at 2 46 38 AM" src="https://github.com/user-attachments/assets/659bd9bd-587d-4398-b2c0-abf57401e8cd">
<img width="868" alt="Screenshot 2024-10-24 at 3 00 01 AM" src="https://github.com/user-attachments/assets/88799d8c-af0b-4dbf-9055-3308f582c08f">
<img width="855" alt="Screenshot 2024-10-24 at 2 52 00 AM" src="https://github.com/user-attachments/assets/64fcc723-ccec-4624-93d0-a5de3c3b4337">


3. Explanation

This section explains the code, the workflow, and how we deployed the application.

1. Frontend (HTML Form)

The frontend consists of a simple HTML form that allows users to upload an image. It uses enctype="multipart/form-data" to send image data to the server.

<form action="/upload" method="POST" enctype="multipart/form-data">
    <input type="file" name="image" accept="image/*" required>
    <button type="submit">Upload Image</button>
</form>

This form sends a POST request to the /upload endpoint.

2. Backend (NodeJS + Express)

The backend handles the server-side logic:

	•	Receives the image uploaded by the user.
	•	Uses a third-party API to analyze the image and retrieve results.
	•	Returns the list of results as an HTML response.

3. API Setup

To set up the API:

	•	Enabled the required API in the developer console.
	•	Created a service account and downloaded the credentials JSON file.
	•	Used these credentials for authentication when making API requests from the server.

4. Deployment

The app was deployed using the following steps:

	1.	Created a app.yaml file for deployment.
	2.	Used Google Cloud SDK commands to deploy the application.

gcloud auth login
gcloud config set project YOUR_PROJECT_ID
gcloud app deploy

4. State of System

Current Status:

	•	The application is fully functional. Users can upload images, and the system interacts with the API to return results.

Known Issues:

	•	None currently. If you encounter issues, feel free to open a GitHub issue in the repository.
