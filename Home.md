Wiki Content:

	1.	App
	2.	Demonstration
	3.	Explanation
	4.	State of System

App

This section provides a direct link to the deployed application:

	•	Link to Deployed Application: [Insert Deployed App Link Here]

You can access and test the image upload functionality by following this link.

Demonstration

Upload Form:
Below is a screenshot of the form where the user can upload an image for analysis:

Results:
After uploading the image, the labels returned by the Google Cloud Vision API are displayed as a list:

Explanation

This section explains the code, the workflow, and how we deployed the application to Google App Engine (GAE).

1. Frontend (HTML Form)

The frontend consists of a simple HTML form that allows users to upload an image. The form uses enctype="multipart/form-data" to send image data to the server.

<form action="/upload" method="POST" enctype="multipart/form-data">
    <input type="file" name="image" accept="image/*" required>
    <button type="submit">Upload Image</button>
</form>

This form sends a POST request to the /upload endpoint on our server.

2. Backend (Node.js + Express)

We used Node.js and Express to handle the server-side logic. The backend performs the following tasks:

	•	Receives the image file uploaded by the user.
	•	Uses the Google Cloud Vision API to analyze the image and retrieve labels.
	•	Returns the list of labels as an HTML response.

Here’s the code for the backend:

const express = require('express');
const multer = require('multer');
const { ImageAnnotatorClient } = require('@google-cloud/vision');
const fs = require('fs');

// Initialize Google Cloud Vision client
const visionClient = new ImageAnnotatorClient({
    keyFilename: './path-to-google-credentials.json'
});

const app = express();
const upload = multer({ dest: 'uploads/' });

// Serve the HTML form
app.get('/', (req, res) => {
    res.sendFile(__dirname + '/index.html');
});

// Handle image upload and processing
app.post('/upload', upload.single('image'), async (req, res) => {
    const filePath = req.file.path;

    try {
        // Call the Google Cloud Vision API
        const [result] = await visionClient.labelDetection(filePath);
        const labels = result.labelAnnotations.map(label => label.description);

        // Display the results in a formatted list
        let responseHTML = '<h1>Detected Labels</h1><ul>';
        labels.forEach(label => {
            responseHTML += `<li>${label}</li>`;
        });
        responseHTML += '</ul>';
        res.send(responseHTML);

    } catch (error) {
        res.status(500).send('Error in image processing: ' + error.message);
    } finally {
        // Clean up the uploaded image
        fs.unlinkSync(filePath);
    }
});

const PORT = process.env.PORT || 8080;
app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});

3. Google Cloud Vision API Setup

To set up Google Cloud Vision:

	•	Enabled the Vision API in the Google Cloud Console.
	•	Created a service account and downloaded the credentials JSON file.
	•	The credentials are used to authenticate API requests from the server.

4. Deployment to Google App Engine

Create the app.yaml file for Google App Engine:

runtime: nodejs18
env_variables:
  GOOGLE_APPLICATION_CREDENTIALS: './path-to-google-credentials.json'

handlers:
  - url: /
    static_files: index.html
    upload: index.html

  - url: /upload
    script: auto

Deploy to Google App Engine:

Install the Google Cloud SDK and log in with your Google Cloud account:

gcloud auth login
gcloud config set project YOUR_PROJECT_ID

Deploy the app to App Engine:

gcloud app deploy

State of System

	•	Current Status: The application is fully functional. Users can upload images, and the system correctly interacts with the Google Cloud Vision API to retrieve labels.
	•	Known Issues:
None currently.
