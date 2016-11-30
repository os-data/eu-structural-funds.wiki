This document shall give an overview on how we made decisions when mapping the raw data of EU subsidies to our fiscal model. In order to create a large database including all data from all European countries for the ESI funds, we had to find a common denominator for understanding fiscal data. Using a modified version of the Open Spendings fiscal data model, see here to get a first idea.     


EU legislation mandates that public authorities publish their spending data online. However, it does not mandate a format which leaves data very heterogeneous. Firstly, the data is often not available in English, which can create errors due to wrong translations. Secondly, the dimension of time can be difficult, dates can differ in their meaning (approval date vs. project’s starting date) or simply their format (year vs. day/month/year). This problem is prominent for amounts, since it is often not noted what a “total amount” entails. Is it the entire cost of the project? Does that mean total amount is EU financing and public national funding? Or could total also include third party amounts? In order to avoid confusion and provide guidance when needed this documentation is supposed to explain the decisions we made, when trying to unify the national data into one large EU subsidy dataset. 


Region
every region (not a code) will become “beneficiary_nuts_region”


Theme
theme_name will refer to the EU’s 11 objectives: 
    Smart Growth
1. Strengthening research, technological development and innovation

2. Enhancing access to, and use and quality of information and communication   technologies (ICT)

3. Enhancing the competitiveness of small and medium-sized enterprises (SMEs)
Sustainable Growth

4. Supporting the shift towards a low-carbon economy in all sectors

5. Promoting climate change adaptation, risk prevention and management

6. Preserving and protecting the environment and promoting resource efficiency
Inclusive Growth 

7. Promoting sustainable transport and removing bottlenecks in key network infrastructures

8. Promoting sustainable and quality employment and supporting labour mobility

9. Promoting social inclusion, combating poverty and any discrimination

10. Investing in education, training and vocational training for skills and lifelong learning

11. Enhancing institutional capacity of public authorities and stakeholders and efficient public administration

theme code would be something like: TO1 (for the First Thematic Objective)
sometimes the content of the files does not really fit any of these things, but is still closest to the “theme_name” category - then it will be mapped accordingly 


Priority
priority_label is the more detailed description of one of the themes such as:
Fostering innovation, cooperation, and the development of the knowledge base in rural areas - which in this case would correspond to objective 1 
also mapping intervention categories here 
priority_number is then 1a 
what about Investment priorities


County
usually it is clear what a county is 
if a field cannot be mapped, but it is not the city and not the region, then it is usually the county 
similar translations could be district, municipality…




Dates
date of contract or similar - will be marked as approval_date 


for LOIC: in case there is no starting_date, use approval_date, if that does not exist use single_year 
ERDF data for Austria does not provide a single date - could just choose 2007 instead ?
approval date can be a single year as well!
project_duration (when two dates are in one column) - should be split 


Amount
total_amount is defined as the total public amount spent on the project! This is the most frequently occurring number throughout EU data


if total amount is not present but other amounts are - then they can be calculated by adding national amount + eu cofinancing amount 
exceptions: South East Ireland - noted accordingly






CCI Number: if we have Country, Region and Fund Acronym we can try to find the CCI Number - this then indicates the operational programme 


2014DE05SFOP002
year + country code + Directorate General + Fund + Type + ID 


2014 +     DE           +         05        +  SF        + OP    + ID 


cofinancing rates cannot be inferred from cci_codes, they depend on the thematic objectives
difference really lies in the operational programmes
if one country has only one operation programme then it has only one cci-code and we can match it easily 
if there are several different operational programmes we might be able to match it based on the fund and the region 
still might not be possible due to references to the thematic objectives (e.g. poland) 




detailed explanation to be found here:
https://ec.europa.eu/sfc/sites/sfc2014/files/QG%20pdf/CCI_0.pdf 


Directorate General - EU Ministry
05 usually indicates ESF 
16 usually indicates ERDF 
Fund: varies between absolute indicators as SF (EFS), RF (ERDF), CF (Cohesion)
however, there are also joint programmes - where the Fund indicates M2 which stands for ESF + ERDF 
