## The API has 4 major endpoints `/alerts`, `/profile`, `/uploads`, `/concerns`.

### Which enables the users to:

1. Create their profiles and follow an environmental concern/issue
2. Search for other users who have similar interests
3. Upload environmental data, report incidents and upload educational resources
4. Search and list resources by their name or environmental concern
5. Search for data or reports based on:
   - The ID for the data or the title for the report
   - The location for the data or the report
   - Get all data o reports that are related to a certain concern
   - Search a piece of data or report based on a search text (text search),returning all reports or data that has text with similar or 
     identical  meaning for the search prompt

6. Set alerts for when data or a report is uploaded with specific specifications

   The user can receive alerts whenever there is:
   - Data with a numeric value that is lower, higher, or equal to an amount they set
   - Data related to a concern they set an alert for
   - Report related to a concern they set an alert for
   - Report that has keywords or a piece of text that is identical or has the same meaning as a text alert set by the user


### How does the API classify the uploads under their appropriate environmental concern?
The NLP Matcher utilizes the RoBERTa Large model and is exposed through Flask. It matches a specific phrase with a set of other phrases and determines if any of the phrases match the meaning of the main input phrase. This API is used for text-based alerts and text search operations. More information about it can be found [here](https://github.com/sohaib-arafat/nlp_matcher). Additionally, the system allows users to add new concerns to the database only if they are not similar in meaning to other concerns, such as "Wildfire" and "Forest Fire" ([NLP Matcher](https://github.com/sohaib-arafat/nlp_matcher)).

### How do we handle user defined alerts?
Alerts must be fired whenever there is a new entry in the database that matches the alerts trigger. However, it is not efficient to handle them directly in the API. The response time would significantly rise, especially during data and report uploading operations. Triggering an external script using HTTP requests is also not efficient. It requires an instance of the script running for each upload. Imagine there are 10 uploads at the same time; that would be costly. Instead, we can use [Google Cloud Pub/Sub](https://cloud.google.com/pubsub?hl=en), an asynchronous messaging service. This way, each time there is a new data or report upload, we can trigger a script that is running on Google Cloud servers by sending it a message via Pub/Sub  (the triggreing is done by  [Google Cloud Eventrac](https://cloud.google.com/eventarc/docs/run/pubsub)). In the message, the uploaded content is included, so the script can handle it and send emails to the users with the appropriate alerts.You can find the script here: [Alerts Handler](https://github.com/sohaib-arafat/alerts_handler).

### How and where we are we hosting all these code bases?
They are all hosted using Google Cloud, but each of them uses a different service. The Eco Track API and Alerts Handler use [Google Cloud Functions](https://cloud.google.com/eventarc/docs/run/pubsub), a serverless event-driven computing service similar to AWS Lambda. The NLP Matcher API uses [Google Cloud Run](https://cloud.google.com/eventarc/docs/run/pubsub), a serverless computing service that allows you to run Docker images in the cloud. The database is also hosted using [Google Cloud SQL](https://cloud.google.com/sql?hl=en), which is similar to AWS RDS service.


### Other technical details
