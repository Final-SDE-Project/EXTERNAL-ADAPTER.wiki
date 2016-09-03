#External Adapter Service
This service has to external API connection. One is BMI calculator the other one is Random Famous Quotes. This service sends the necessary JSON packages to the external APIs and then turns back the result to the Storege-Service.

Location of the RESTful Server: http://sde-external.herokuapp.com/external/

##Methods
**external/quote - this will return one famous random quote with its author.**

 Example output `{"id":1564,"quote":"You can't build a reputation on what you're going to do.","author":"Henry Ford","permalink":"http:\/\/quotesondesign.com\/?p=1564"}`

**external/bmi?weight=70&height=175 - this will return the BMI value of the person and ideal_weight suggestion**

Example input `HttpResponse<JsonNode> response = Unirest.post("https://bmi.p.mashape.com/").header("X-Mashape-Key", "GuCjdAkWBjmshMRXs16T2VGWetJjp1O8iU6jsnG51qatFngVJo") .header("Content-Type", "application/json").header("Accept", "application/json").body("{\"weight\":{\"value\":\"70.00\",\"unit\":\"kg\"},\"height\":{\"value\":\"175.00\",\"unit\":\"cm\"},\"sex\":\"m\",\"age\":\"26\"}").asJson();`

Example output `{"weight":{"kg":"70.00","lb":"154.32"},"height":{"m":"1.75","cm":"175.00","in":"68.90","ft-in":"5-8.9"},"bmi":{"value":"22.9","status":"Normal (healthy weight)","risk":"Low Risk (healthy range)","prime":"1.0"},"ideal_weight":"65.1kg to 79.5kg","surface_area":"1.85","ponderal_index":"13.1","bmr":{"value":"1679.00"}}`

