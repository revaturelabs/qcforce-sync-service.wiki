# Validations
1. The Sync Service currently verifies whether or not duplicate data is sent through the message queue. 
2. Given the asynchronous nature of the application, if two instances of the Sync Service pull data from the Google Sheet at the same time, then the probability of sending duplicate data through the messaging queue is minuscule.
   * In fact, even if duplicate data is sent, data consistency is still eventually achieved.
3. The Sync Service has been tested and designed such that if **N** instances are running, as long as the message queue can handle the number of messages entering the queue, stable asynchronous data retrieval and stable asynchronous data transfer will still be achieved. 
4. The Survey Service keeps an accurate count of the number of Form Responses sent through the messaging queue. The count in the database corresponds to the Form Response Id of the last Form Response sent through the messaging queue.
   * By default, this count is initialized at 0.