Today’s client brief
Client brief: “Candidates give us a PIN code but often mistype their city. Look the city and state up from the PIN code.” India Post data is available through a free public web service. Today Salesforce calls it.
20.1 Allow the call
On Candidate add PIN Code (Text 6), City (Text 80), State (Text 80).
created city,pin code, state
Setup > Remote Site Settings > New: name PostalPinCode, URL https://api.postalpincode.in. Salesforce blocks calls to sites not listed here.
<img width="1886" height="560" alt="image" src="https://github.com/user-attachments/assets/6974dd15-2ebf-43de-83a6-aeb7e870a0fe" />
20.2 The service
public with sharing class PinCodeService {
    public class PinCodeException extends Exception {}

    public static Map<String, String> lookup(String pinCode) {
        HttpRequest req = new HttpRequest();
        req.setEndpoint('https://api.postalpincode.in/pincode/'
            + EncodingUtil.urlEncode(pinCode, 'UTF-8'));
        req.setMethod('GET');
        req.setTimeout(10000);
        HttpResponse res = new Http().send(req);
        if (res.getStatusCode() != 200) {
            throw new PinCodeException('PIN service returned ' + res.getStatusCode());
        }
        List<Object> body = (List<Object>) JSON.deserializeUntyped(res.getBody());
        Map<String, Object> first = (Map<String, Object>) body[0];
        List<Object> offices = (List<Object>) first.get('PostOffice');
        if (offices == null || offices.isEmpty()) {
            throw new PinCodeException('Unknown PIN code: ' + pinCode);
        }
        Map<String, Object> office = (Map<String, Object>) offices[0];
        return new Map<String, String>{
            'city' => (String) office.get('District'),
            'state' => (String) office.get('State')
        };
    }
}
created apex class as pincodeservice
Try it: System.debug(PinCodeService.lookup('500081')); Then set a candidate’s City and State from the result. Call the service before any insert or update in the same script: Salesforce refuses a callout after unsaved changes.
<img width="849" height="191" alt="image" src="https://github.com/user-attachments/assets/31c3035a-46cd-443f-bfe0-7ef4a4edc80c" />
<img width="1127" height="781" alt="image" src="https://github.com/user-attachments/assets/bde44462-d403-4855-ab9a-b2e59e1f05d6" />
System.debug(PinCodeService.lookup('500081'));<img width="893" height="124" alt="image" src="https://github.com/user-attachments/assets/56e164c6-945a-484c-8336-b264038d4608" />
List<Candidate__c> canList = [
    SELECT Id, Name, PIN_Code__c, City__c, State__c
    FROM Candidate__c
    WHERE PIN_Code__c = '500081'
    LIMIT 1
];

if (!canList.isEmpty()) {

    Candidate__c can = canList[0];

    Map<String, String> result =
        PinCodeService.lookup(can.PIN_Code__c);

    can.City__c = result.get('city');
    can.State__c = result.get('state');

    update can;

    System.debug('Candidate updated successfully');

} else {
    System.debug('No Candidate found');
}
<img width="872" height="173" alt="image" src="https://github.com/user-attachments/assets/e4f54450-4c62-4393-933a-21d6e0564fda" />
20.3 Test without the internet
Tests are not allowed to call real services. A mock returns a fixed answer:
<img width="968" height="735" alt="image" src="https://github.com/user-attachments/assets/a4997e18-2540-4874-87c8-5ac1c6eb5b93" />
Bonus challenge
Add a second test where the service answers with "PostOffice":null and assert that PinCodeException is thrown. Then read about Named Credentials: why are they better than Remote Site Settings for services that need a password or key?
<img width="1578" height="799" alt="image" src="https://github.com/user-attachments/assets/65fb0dc2-577a-4bef-8c49-66b93177a094" />
<img width="964" height="166" alt="image" src="https://github.com/user-attachments/assets/bfd55d1f-dc19-4d27-8716-a977ed19c755" />
changed code
<img width="1078" height="413" alt="image" src="https://github.com/user-attachments/assets/1ca4692d-e59a-4170-a521-a2bcb46d74da" />
<img width="1153" height="659" alt="image" src="https://github.com/user-attachments/assets/38209c0c-de3a-4cdf-b328-a54c845dcaa6" />
<img width="1030" height="593" alt="image" src="https://github.com/user-attachments/assets/f6ee510b-09de-43ac-bf8d-5ff97c8f64fb" />
<img width="1343" height="598" alt="image" src="https://github.com/user-attachments/assets/683ed44d-f432-4ea5-a6e6-5098a018d6cf" />
<img width="712" height="223" alt="image" src="https://github.com/user-attachments/assets/c5bd7b37-19c3-45ec-8ff7-90ba76ac3fea" />
System.debug(PinCodeService.lookup('530001'));
<img width="830" height="188" alt="image" src="https://github.com/user-attachments/assets/118fd347-26ff-476d-9aba-44581b363025" />
List<Candidate__c> canList = [
    SELECT Id, Name, PIN_Code__c, City__c, State__c
    FROM Candidate__c
    WHERE PIN_Code__c = '530001'
    LIMIT 1
];

if (!canList.isEmpty()) {

    Candidate__c can = canList[0];

    Map<String, String> result =
        PinCodeService.lookup(can.PIN_Code__c);

    can.City__c = result.get('city');
    can.State__c = result.get('state');

    update can;

    System.debug('Candidate updated successfully');
    System.debug(can.City__c);
    System.debug(can.State__c);

} else {
    System.debug('No Candidate found');
}
<img width="737" height="217" alt="image" src="https://github.com/user-attachments/assets/766cba23-fdfb-4480-a09b-5bfdc6d07eb8" />
## Day 20 — Talking to Other Systems

### Business Requirement
Retrieve a Candidate's City and State using their PIN code through an external postal API.

### Implementation
- Created PIN Code, City and State fields on Candidate.
- Configured Remote Site Settings.
- Created PinCodeService Apex class.
- Implemented HTTP GET callouts.
- Parsed JSON responses using List and Map.
- Handled unknown PIN codes using custom exceptions.
- Created positive and negative test methods using HttpCalloutMock.
- Configured Named Credentials and External Credentials.

### Challenges and Solutions

| Challenge | Solution |
|---|---|
| SOQL QueryException | Used List and isEmpty() to handle empty results. |
| Query Editor execution error | Used Execute Anonymous for Apex code. |
| Test class compilation errors | Corrected class structure and brackets. |
| Invalid PIN code response | Implemented custom exception handling. |
| External API testing | Used HttpCalloutMock instead of real callouts. |
| Named Credential access error | Identified principal access and permission set configuration as the solution to verify. |

### Test Results
- Positive test: Passed
- Negative test: Passed
- Total tests: 2
- Failures: 0

### Key Learnings
- HTTP callouts must happen before DML when there is pending work in the same transaction.
- Named Credentials help manage external endpoints and authentication securely.
- Mock









