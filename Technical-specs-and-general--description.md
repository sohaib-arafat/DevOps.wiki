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
The user is not required t provied the envroinel cocnern for anything uploaded.Insteda we created an AI powerd text matcher using the RoBERTa large model and exposing it using Flask.What it does that it matches a recives a certain phrase and a set of other phrass and returns wither any of the phrrases mathed the menaing fo the main inout phrase.We also nused this API for handling text based alerts and text search operations.You can find more about it here: [NLP Matcher](https://github.com/sohaib-arafat/nlp_matcher)