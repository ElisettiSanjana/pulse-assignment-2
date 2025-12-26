#### **----SaaS Product Review Scraper----**

######  **Project Overview:**

&nbsp;       *I built this tool to automatically collect and organize software reviews for specific companies.* 

       *While the assignment mentions both G2 and Capterra, I chose to focus this project on Capterra.*

      *I found that Capterra is very reliable for automation, which ensures the script runs smoothly and provides accurate data every time.*



###### <b>---Features:</b>

&nbsp;  1.**Smart Date Filtering:**

        *The script has a built-in "brain" that checks the date of every review. It only saves the reviews that fall between the start and end dates you choose.*

&nbsp;  **2.Bonus Data Collection**:

&nbsp;       *I went beyond the basic requirements by capturing the Reviewer’s Name and their Star Rating for every review.*

&nbsp;  **3.Clean JSON Output**:

&nbsp;       *All collected data is saved into a neat output.json file, making it easy to read and use.*



###### **----Third-Party Tools Used**

    **1.Playwright:** *This is the main engine I used to automate the browser and read the website content*.

    **2.Python Datetime:** *I used this library to help the script understand and compare review dates accurately.*

<b>    3.JSON Library:</b> *This allows the script to save the final list of reviews in the required format.*



###### <b>-----Bonus Points Summary</b>

&nbsp;   **To show my technical skills, I added several extra features:**

&nbsp;        **1.Captured Additional Information**: *Included Reviewer Name and Star Rating.*

&nbsp;        **2.Detailed Documentation**: *Created this README to make the project easy for others to set up and run.*

&nbsp;        **3.Error Handling:** *The script is designed to handle common issues, like slow-loading pages or missing data.*

###### 

###### **---How to Run the Script**

&nbsp;     //**Activate the Environment:** *Open your command window in this folder and type*:

&nbsp;               **.\\venv\\Scripts\\Activate.ps1**

&nbsp;     //**Start the Script:** *Type python main.py and press Enter*.

&nbsp;     //**Enter the Details:**

&nbsp;           **Company Name:** *Type the software you want to search for (e.g., "Slack")*.

&nbsp;           **Dates:** *Enter your start and end dates (YYYY-MM-DD).*

&nbsp;           **Source:** *Type Capterra.*

&nbsp;     //**Check the Output:** *Once it says "Success," open the output.json file in your folder to see your results!*

