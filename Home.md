Sure! Here’s the content formatted for GitHub Wiki, ready for you to copy and paste directly:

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

Link to Deployed Application: [Insert Link Here]

You can access and test the application by following this link.

2. Demonstration

Upload Form:

Below is a screenshot of the form where users can upload an image for analysis:

Insert Screenshot of the Upload Form

Results:

After uploading the image, the results are displayed as a list:

Insert Screenshot of Results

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

Feel free to update placeholders like [Insert Link Here] and add screenshots as needed. Let me know if you need any adjustments!