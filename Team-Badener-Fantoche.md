# Team-Badener-Fantoche 
Kui Hong Lim (Charlene) :cherry_blossom: Nino Bachmann :tulip: Paul Tanner :maple_leaf: Sergio Guarino :four_leaf_clover:       

***

##  INTRODUCTION
Badener-Fantoche lab specializes in rapid analysis of pregnancy and blood test. Equipped with state-of-the-art laboratory equipment, Badener-Fantoche offers the fastest, cleanest, and friendliest testing lab.

## 1. Process Discovery

### As-Is Process Model

**The Business Process diagram of "Badener-Fantoche Lab" before digitalization:**

![Manual_Process_Full](https://user-images.githubusercontent.com/109915772/208058331-02de77e9-5c51-427a-a4d0-ea700379bed9.jpg)

||
| ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| When a sample is received, the admin will first register the sample, annotate it before record the sample information into the system. Subsequently, the sample analysis procedure is being assigned to a lab researcher who will first run the examination, then check and compile the result before sending it to the physician. The physician will later validate the test result. If the result is validated, patient will be consulted, else, a request of repeat examination will be made. Towards the end of the process, a report will be sent for insurance claim. If the claim is approved, an invoice will be issued to the payers from the accountant, else the patient will be informed via traditional method and channels (i.e. paperwork) to make the payment. When the payment is received, the patient file and its report will be stored and archived. |

| **Process Role** | **Task-list** |
|:------------:|--------|
| Admin     | Register, annotate, and record sample; send report, and inform patient about payment |
| Lab technician | Run examination; check and compile result |
| Physician (in-house) | Validate test result and consult patient |
| Accountant | Run calculation to prepare the invoice |
| Customer (insurer) | Approve whether test report is claimable |
| Customer (patient) | Receive consultation |

***

## 2. PROCESS ANALYSIS (OVERVIEW) 

| **Challenges of the manual business process** | **Impact** |
|:------------:|--------|
| Human error due to manual processes​ | Lack of SOP which do not meet the Laboratory Audit |
| Reliance on analog system for workflow purposes​ | System is obsolete and inefficient |
| Time consuming manual task | Makes repetitive administrative tasks uneconomical and tedious |

***

## 3. PROCESS REDESIGN (OVERVIEW) 

Our goals to digitalize the business process of Badener-Fantoche lab: 

| **Goal** | **Approach** |
|:------------:|--------|
| **Reduce costs** | ​Reducing common errors and number of times human work on manual tasks will lead to cost efficiency |
| **Increase efficiency** |​ Standardize and automate repetitive manual tasks (i.e., supporting process) to meet industry regulation and compliance |
| **Increase reliability**​ | Standardized and automated process flow could increase customer's satisfaction, thus increase business reliability |

**Steps taken to achieve a digitalized business process**:​ 
1. Digitalization of blood sample registration process​
2. Automation of invoicing process​
3. Automation of result reporting process​
4. Aiding in the manual diagnostic process with decision table​
5. Streamlining and creating a digital collaborative workflow system from beginning to end​

### To-Be Process Model

**Digitalized Business process diagram of ***"Badener-Fantoche Lab"*** :**

![1712_fullprocess](https://user-images.githubusercontent.com/109915772/208263799-07aa9aa4-084f-4acc-ad31-81f307633d4d.png)

During the digitalization process, the customer is defined as the healthcare providers (clinical / medical practices representatives) and payers (insurance providers). Here, patient is part of the B2B2C business process and will not be considered as a customer in the bpmn diagram.

***

##  4. PROCESS IMPLEMENTATION 

The scenario begins when the customer fills in a patient's information on the **Blood Sample Registration** form that can be found on [Badener-Fantoche website](https://sites.google.com/view/team-badener-fantoche/home). Our website was built using [Google Sites](https://sites.google.com/) and the **Google Sheets** form was integrated into the website. 

The customer fills in all necessary information in the form and submit it:
![Web capture_15-12-2022_14549_docs google com](https://user-images.githubusercontent.com/109915772/207886788-65e72a8a-9592-4920-b425-69a405df339e.jpeg)

Once submitted, **Blood Sample Registration** form makes a web request on **Make** (formerly Integromat) and triggers the **Start** event in our process model on Camunda bpmn. Information provided on **Blood Sample Registration** are automatically saved on **Google sheets**. Each registration form generates its own UID (Unique Identifier) during the submission. The selected test type (i.e., Pregnancy test) and the UID (which will appear as Business-Key on Camunda Cockpit) will be sent to Camunda.

![WhatsApp Image 2022-12-15 at 16 32 39](https://user-images.githubusercontent.com/109915772/208078010-c5c932a4-34ff-4494-a467-96b94e05bd60.jpeg)

The laboratory conducts the following tests:

| Number | Test Type               |
|:------:|:-----------------------:|
| 1.     | Pregnancy Test          |
| 2.     | Blood Type Test         | 

A **Lab Sheets** created on **Google Sheets** records all the registration automatically each time a form is submitted, as below:

![image](https://user-images.githubusercontent.com/109915772/208316137-4d0a6b78-4b11-42e5-afff-592b577b0ee9.png)

The accountant checks and approves the order (**Blood Sample Registration**) he/she has received from the customer. If the **order is incomplete**, the accountant will reject the order, and the customer will be informed automatically over email. 

![image](https://user-images.githubusercontent.com/109915772/208305514-273b09d4-de79-4aee-afe5-c74c3d30a36a.png) ![image](https://user-images.githubusercontent.com/109915772/208305683-625195e9-a1fb-4a19-849e-d3ef094335ea.png)


The accountant rejects any incomplete order. A token will move to service task "Cancel Order" for each rejection, which will trigger the **Webhooks**. With the UID (Business-Key), Camunda will be able to trace back to the correct column on **Lab Sheets** to identify the right customer's contact for mailing. Process instance is deleted on Camunda using REST-API (Delete).

**_An auto-generated email to inform the customer about an incomplete order:_**
![WhatsApp Image 2022-12-18 at 16 28 02](https://user-images.githubusercontent.com/109915772/208306996-70a3cf2b-44ff-4d39-9ee1-8706740f9e35.jpeg)

**_An approved order and its Business-Key_**

![image](https://user-images.githubusercontent.com/109915772/208306003-19ed4275-a861-4341-b67c-b6eb39cc5b3c.png)

If the order is complete, the lab researcher proceeds to analyze the sample and make diagnosis interpretation based on the test result. 

![image](https://user-images.githubusercontent.com/109915772/208306026-e5f2fe74-f164-47fb-a1f4-56f1b19ab24b.png)

The lab researcher will fill in the result before sending it to the physician, an example is shown below for the selected "Blood test":
![image](https://user-images.githubusercontent.com/109915772/208306053-53e3beae-8d7a-4383-b1b5-0621b984011c.png)

**A table with test result for diagnosis purposes:**
| Number | Test Type               | Antigen Type | Rh Protein | hCG level | diagnosis |  
|:------:|:-----------------------:|:------------:|:---------:|:---------:|:-----:| 
| 1.     | Pregnancy Test          | - | - | "<5", "[5..25]", ">25" | "pregnant", "not pregnant", "invalid" | - | 
| 2.     | Blood Type Test         | "A", "B", "AB", "None" | "Yes", "No" | - | "A positive", "A negative", "B positive", "O positive", "O negative", "AB positive", "AB negative", "invalid" |

****Decision Making Table** : Diagnosis appears as below:**

![image](https://user-images.githubusercontent.com/109915772/208168491-9905e90b-d9db-4e7c-beb4-253d1fb2eb48.png)

All test results must be validated by a physician. The physician will request a re-examination from the lab team if the he/she feels that the analysis is invalid. Here, an intermediate **Conditional Boundary Event** was built to check if the validation status was changed (for this process we set the counter to 2), then the corresponding user task will be interrupted: There is a limit of 2 re-examinations request and if the test result is still not validated, the customer will be informed that more samples are required. This is done automatically over **Make** using the same principals as described above **order is incomplete**.

![image](https://user-images.githubusercontent.com/109915772/208306305-4b785f14-c4ca-439d-a36d-ce59eedb5e62.png)

_**An auto-generated email to inform the customer about a test result that aren't approved and next step:**_
![unvalidate test result](https://user-images.githubusercontent.com/109915772/208307076-2870d14c-a807-4809-9278-dc019fa42a03.jpeg)

The diagnostic interpretation that has been validated by the physician shall proceed to the next process. An analysis report shall be generated with the invoice generated automatically based on the price list shown below. 

![image](https://user-images.githubusercontent.com/109915772/208097994-aea3ead5-f912-4e0c-903b-c1b7ac738e54.png)

****Decision Making Table** : Price list for the different test:**

![image](https://user-images.githubusercontent.com/109915772/208301416-3155acff-ab1d-47c7-b781-aed207621ec7.png)

Both the report and invoice will be sent to the customer using **Make**.

_**An auto-generated email to inform the customer about a test result and invoice payment:**_
![lab test result and price ](https://user-images.githubusercontent.com/109915772/208307187-a4afa95a-cef1-4c06-a7d3-312a3055eb0a.jpeg)

On the backend, the process is triggered by Camunda over **Webhooks**. During this step, Camunda sends the **Business-Key** and **process-instance-id** to **Make**. The Business-Key is then used to make a **REST-API (Post)** request to Camunda to ask for the test results and the total sum payable from the **Price List**. Both test result (also known as **Report**) and the price (**invoice**) will be issued together to the customer.
![Make](https://user-images.githubusercontent.com/109915772/208308410-04e20e51-e047-4edb-aea3-b921cdef1eee.jpeg)

| Process Owner | Group Type | Task-list |
|:------------:|:----------:|:--------:|
| Lab technician | Lab team | READ |
| Physician (in-house) | Medical team | READ  |
| Accountant | Initiator | READ, START |
| Customer | Customer   | READ  |

***

## 5. PROCESS MONITORING & EVALUATION 

With digitalization, the entire business process and its process owner involved has been reduced, approximately 50% reduced from 18 steps to only 8 steps to complete a laboratory test. Good news is the admin personnel whose role is automated gets to receive further training to move up the process value chain.   

**Outcomes​**
* Reduction in employee count through automation of administrative and repetitive tasks​
* Creation of digital workflow system with **Camunda**, **Make** and **Google Workspace**​
* Automation of key tasks: Registration, Invoicing, and Report Generation​
* Digitalization of reports and invoices​
* Streamlined digital workflow system​

​**Benefits**​
* Reduction in overhead costs​
* Faster workflow and business process​, which will make it easier to build best practices that aligns with regulation and compliance
* Reduction in human error​
* Improved reliability with less reliance on analog systems

***

## 6. FUTURE

With state-of-the-art equipment, we would like to increase the number of test for our customers, include bar code scanning and add decision table for insurable test to further digitalize the process and enhance process efficiency. Besides, we will evaluate a suitable type of data warehouse model to store customer's and confidential patient's data. With the data generated during the process, we will be able to extract and extrapolate information to perform different analytics (i.e., descriptive, predictive) that provides us with insights to make informed business decisions, help us lay the foundation to meet regulatory requirements and audit-readiness, and improve customer's experiences in a secure manner. 



