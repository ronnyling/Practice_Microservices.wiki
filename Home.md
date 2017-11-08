# Welcome to the Practice_Microservices wiki!

Instructions - requires mySQL db and deploy both Practice_MicroservicesContd & Practice_Microservices to work
***
## TASK 1 - Retrieve using a GET
***
***
//added entry which location is malaysia
//SQL Query to add user
***
`INSERT INTO `db_example`.`staff` (`eid`, `age`, `career_lvl`, `email`, `f_name`, `gender`, `job_title`, `l_name`, `location`) VALUES ('1', '25', '11', 'ronny@gmail', 'ronny', 'male', 'app dev analyst', 'ling', 'malaysia');`
> http://localhost:8080/rankingProfile/task1.1/{eg.malaysia} 

***
## Task 2 - Retrieve sales record for user in another MS(Practice_MicroservicesContd) using GET
***
***
//added transaction for user ronny
//SQL query to add sales transaction
***
`INSERT INTO `db_example`.`sales_record` (`transaction_no`, `sales_person`, `transaction_amt`, `transaction_name`) VALUES ('1', 'ronny', '10888', 'sold a kidney');`
> http://localhost:8080/rankingProfile/task2/{eg.ronny}

***
## Task 3 - Use a POST to register new user
***
***
//added user ronny with location singapore
//check using get http://localhost:8080/rankingProfile/task1.1/singapore
***
> http://localhost:8080/rankingProfile/task3?eID=5&fName=first&lName=last&gender=apachehelicopter&age=44&email=hacked@gmail.com&jobTitle=Hacker&careerLvl=jobless&location=singapore

***
## Task 4 - Use a PUT to update user location
***
***
//body indicates changing user ronny of eid 5 location from singapore to new location
//check using http://localhost:8080/rankingProfile/task1.1/new location
***
> http://localhost:8080/rankingProfile/task4?eID=5

> {	
> 	"eID":5,
> 	"fName":"steven",
> 	"lName":"something",
> 	"gender":"femme fatale",
> 	"age":22,
> 	"email":"gg@gmail",
> 	"jobTitle":"analyst",
> 	"careerLvl": 11,
> 	"location":"new location"
> }
***
## Task 5 - Use a DELETE to deregister user
***
***
//delete user with eid 5
***
> http://localhost:8080/rankingProfile/task5?eID=5

