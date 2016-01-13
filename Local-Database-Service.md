## Local Database Service Endpoints

WSDL files available here: https://stark-fortress-2351.herokuapp.com/ws/people?wsdl

Available SOAP services:
<br/>**readPersonList()**: _it returns all the person information from the database_
* **Body**
```xml
<soap:Envelope
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
  <soap:Body xmlns:m="http://soap.assignment.introsde/">
  <m:readPersonList>
  </m:readPersonList>
</soap:Body>
</soap:Envelope>
```
* **Response**
```xml
<?xml version="1.0" ?>
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
    <S:Body>
        <ns2:readPersonListResponse xmlns:ns2="http://soap.assignment.introsde/">
            <person>
                <idPerson>1</idPerson>
                <firstname>Tiziano</firstname>
                <lastname>Antico</lastname>
                <birthdate>1992-04-13 00:00:00</birthdate>
                <email>tiziano.antico@gmail.com</email>
                <username>Tiziano92</username>
                <currentHealth/>
                <Goals/>
            </person>
            <person>
                <idPerson>2</idPerson>
                <firstname>Marco</firstname>
                <lastname>Rossi</lastname>
                <birthdate>1945-01-01 00:00:00</birthdate>
                <email>rossi.marco@hotmail.it</email>
                <username>marco156</username>
                <currentHealth/>
                <Goals/>
            </person>
            <person>
                <idPerson>3</idPerson>
                <firstname>Linda</firstname>
                <lastname>Verdi</lastname>
                <birthdate>1993-12-18</birthdate>
                <email>linda@yahoo.com</email>
                <username>LinDa</username>
                <currentHealth/>
                <Goals/>
            </person>
        </ns2:readPersonListResponse>
    </S:Body>
</S:Envelope>
```

<br/><br/>**readPerson()**: _it returns all the information related to the specified ID person (both goals and life statuses also)_
* **Parameters**
 * personId
* **Body**
```xml
<soap:Envelope
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
  <soap:Body xmlns:m="http://soap.assignment.introsde/">
  <m:readPerson>
      <personId>1</personId>
  </m:readPerson>
</soap:Body>
</soap:Envelope>
```
* **Response**
```xml
<?xml version="1.0" ?>
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
    <S:Body>
        <ns2:readPersonResponse xmlns:ns2="http://soap.assignment.introsde/">
            <person>
                <idPerson>1</idPerson>
                <firstname>Tiziano</firstname>
                <lastname>Antico</lastname>
                <birthdate>1992-04-13 00:00:00</birthdate>
                <email>tiziano.antico@gmail.com</email>
                <username>Tiziano92</username>
                <currentHealth>
                    <lifeStatus>
                        <idMeasure>1</idMeasure>
                        <measureType>
                            <idMeasureDef>1</idMeasureDef>
                            <measureType>weight</measureType>
                            <measureValueType>double</measureValueType>
                        </measureType>
                        <dateRegistered>2015-12-22 00:00:00</dateRegistered>
                        <measureValue>78</measureValue>
                    </lifeStatus>
                    <lifeStatus>
                        <idMeasure>4</idMeasure>
                        <measureType>
                            <idMeasureDef>4</idMeasureDef>
                            <measureType>sleep</measureType>
                            <measureValueType>double</measureValueType>
                        </measureType>
                        <dateRegistered>2015-12-22 00:00:00</dateRegistered>
                        <measureValue>6.5</measureValue>
                    </lifeStatus>
                </currentHealth>
                <Goals>
                    <Goal>
                        <idGoal>1</idGoal>
                        <measureType>
                            <idMeasureDef>1</idMeasureDef>
                            <measureType>weight</measureType>
                            <measureValueType>double</measureValueType>
                        </measureType>
                        <goalValue>93</goalValue>
                    </Goal>
                    <Goal>
                        <idGoal>2</idGoal>
                        <measureType>
                            <idMeasureDef>4</idMeasureDef>
                            <measureType>sleep</measureType>
                            <measureValueType>double</measureValueType>
                        </measureType>
                        <goalValue>8</goalValue>
                    </Goal>
                </Goals>
            </person>
        </ns2:readPersonResponse>
    </S:Body>
</S:Envelope>
```

<br/><br/>
**readPersonGoals()**: _it returns all the Goal information related to a specified ID person_
* **Parameters**
 * personId
* **Body**
```xml
<soap:Envelope
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
  <soap:Body xmlns:m="http://soap.assignment.introsde/">
  <m:readPersonGoals>
      <personId>1</personId>
  </m:readPersonGoals>
</soap:Body>
</soap:Envelope>
```
* **Response**
```xml
<?xml version="1.0" ?>
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
    <S:Body>
        <ns2:readPersonGoalsResponse xmlns:ns2="http://soap.assignment.introsde/">
            <Goal>
                <idGoal>1</idGoal>
                <measureType>
                    <idMeasureDef>1</idMeasureDef>
                    <measureType>weight</measureType>
                    <measureValueType>double</measureValueType>
                </measureType>
                <goalValue>93</goalValue>
            </Goal>
            <Goal>
                <idGoal>2</idGoal>
                <measureType>
                    <idMeasureDef>4</idMeasureDef>
                    <measureType>sleep</measureType>
                    <measureValueType>double</measureValueType>
                </measureType>
                <goalValue>8</goalValue>
            </Goal>
        </ns2:readPersonGoalsResponse>
    </S:Body>
</S:Envelope>
```

<br/><br/>
**updatePersonGoal()**: _it update the value of a specified person's goal_
* **Parameters**
 * personId
 * singleGoal
* **Body**
```xml
<soap:Envelope
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
  <soap:Body xmlns:m="http://soap.assignment.introsde/">
  <m:updatePersonGoal>
      <personId>1</personId>
      <singleGoal>
          <measureType>
              <measureType>weight</measureType>
          </measureType>
          <goalValue>96</goalValue>
      </singleGoal>
  </m:updatePersonGoal>
</soap:Body>
</soap:Envelope>
```
* **Response**
```xml
<?xml version="1.0" ?>
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
    <S:Body>
        <ns2:updatePersonGoalResponse xmlns:ns2="http://soap.assignment.introsde/">
            <updateGoal>
                <idGoal>1</idGoal>
                <measureType>
                    <idMeasureDef>1</idMeasureDef>
                    <measureType>weight</measureType>
                    <measureValueType>double</measureValueType>
                </measureType>
                <goalValue>96</goalValue>
            </updateGoal>
        </ns2:updatePersonGoalResponse>
    </S:Body>
</S:Envelope>
```

<br/><br/>
**savePersonMeasure()**: _it updates the value of a specified person's life status_
* **Parameters**
 * personId
 * lifeStatus
* **Body**
```xml
<soap:Envelope
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
  <soap:Body xmlns:m="http://soap.assignment.introsde/">
  <m:savePersonMeasure>
      <personId>1</personId>
      <lifeStatus>
          <measureType>
                            <measureType>weight</measureType>
                        </measureType>
                        <dateRegistered>2015-12-22 00:00:00</dateRegistered>
                        <measureValue>90</measureValue>
      </lifeStatus>
  </m:savePersonMeasure>
</soap:Body>
</soap:Envelope>
```
* **Response**
```xml
<?xml version="1.0" ?>
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
    <S:Body>
        <ns2:savePersonMeasureResponse xmlns:ns2="http://soap.assignment.introsde/">
            <newValueMeasurement>
                <idMeasure>1</idMeasure>
                <measureType>
                    <idMeasureDef>1</idMeasureDef>
                    <measureType>weight</measureType>
                    <measureValueType>double</measureValueType>
                </measureType>
                <dateRegistered>2015-12-22 00:00:00</dateRegistered>
                <measureValue>90</measureValue>
            </newValueMeasurement>
        </ns2:savePersonMeasureResponse>
    </S:Body>
</S:Envelope>
```



