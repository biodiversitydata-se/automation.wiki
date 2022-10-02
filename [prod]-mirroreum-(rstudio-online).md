# mirroreum / rstudio
- has its own repo https://github.com/biodiversitydata-se/mirroreum
- has its own compose.yml-file (https://github.com/biodiversitydata-se/mirroreum/blob/main/swarm-docker-compose.yml)
- bas-main :  /home/ubuntu/repos/mirroreum 


# How to create a Mirroreum account
- You have to login to the gui
-  to https://mirroreum.biodiversitydata.se/ as the 'admin'-user

in the directory 'accounts' ( /home/rstudio )
- there are a number of files and scripts (R-scripts and bash-scripts)

## Step-1 - fill in the file 'researchers.csv'
- Fill in the users, you will need these;  Lastnames,Firstnames and Email

```
Lastnames,Firstnames,Email
Doe,John,john.doe@example.org 
```

## Step-2 - script 'setup-researcher-accounts.R'
- pre-req: remove or rename the credentials.csv-file (it will be generated)

1. run the below portions of the script
2. the output is the `accounts/user_add.sh`

``` 
#!/usr/bin/Rscript

# setting up users

if (!file.exists("accounts/credentials.csv")) {
  students <- readLines("accounts/researchers.csv")
  # students <- c(students, "MARKUS,SKYTTNER,markus.skyttner@nrm.se")
  users <- read.csv(stringsAsFactors = FALSE, file = textConnection(open = "r", 
    object = gsub("\\s+", "", students, fixed = TRUE)))
  login <- paste0(gsub("\\s+", "",users$Firstnames), ".", gsub("\\s+", "",users$Lastnames))  
  #login <- sapply(strsplit(users$Email, "@", fixed = TRUE), "[[", 1)
  
  pass_url <- paste0("https://www.random.org/passwords/?num=", length(login), "&len=8&format=plain&rnd=new")
  pass <- readLines(pass_url)
  
  users$Login <- login
  users$Pass <- pass
  write.csv(users, file = "accounts/credentials.csv", row.names = FALSE)  
}

users <- read.csv("accounts/credentials.csv")

base_path <- paste0(getwd(), "/skeleton")
home_base <- paste0(getwd(), "/researchers")

add_user <- paste0("sudo useradd -m -s /bin/bash --skel ", base_path,
  " -d ", paste0(home_base, "/", users$Login),                       
  " -p `openssl passwd -1 ", users$Pass, "` ", users$Login)

header <- "#!/bin/bash
# execute this script as super user! 
# (ie chmod +x and sudo ./scriptname.sh)
"

bash_add <- paste0(header, 
  paste(collapse = "\n", add_user))

write(bash_add, file = "accounts/user_add.sh")
```

## Step-3 : run the bash-script 'user_add.sh'
- You have to login to the gui to https://mirroreum.biodiversitydata.se/ as the 'admin'-user
- run this script in the terminal (see the tab)

Verify the account
1. the Terminal: Check if there is a new account beneath the 'researchers'-dir with 'firstname.lastname'
2. the web: Try to log in -> https://mirroreum.biodiversitydata.se/ 



# The admin should sendsmail to the user(s)


## Script-1
```
#!/usr/bin/Rscript
library(mailR)
if (file.exists("accounts/cred-test.csv")) {
  users <- read.csv("accounts/cred-test.csv")
  send.mail(from = "noreply@biodiversitydata.se",
            to = c("xx.yy@gmail.com"),
            subject = "Mirroreum account",
            body = "This is a test body",
            html = TRUE,
            smtp = list(host.name = "mail.biodiversitydata.se", port = 587, user.name = "noreply@biodiversitydata.se", passwd = "iephe9Iewoh7Ohqu", ssl = TRUE),
            authenticate = TRUE,
            send = TRUE)
```

## Script 2

```
#!/usr/bin/Rscript
library(mailR)
setwd('/home/manash/projects/r-projects')
 
sendmail <- function(email, htmlbody){
  send.mail(from = "noreply@biodiversitydata.se",
            to = email,
            subject = "Mirroreum account",
            body = htmlbody,
            html = TRUE,
            smtp = list(host.name = "mail.biodiversitydata.se", port = "587", user.name = "noreply@biodiversitydata.se", passwd = "THEPASSWORD", tls = TRUE),
            authenticate = TRUE,
            send = TRUE)
}
 
if (file.exists("cred-test.csv")) {
  users <- read.csv(
    file = 'cred-test.csv',
    stringsAsFactors = FALSE, 
    strip.white = TRUE,
    sep = ','
  )
  for (i in 1:nrow(users)){
    user <- users[i,]
    body <- paste0("<html><p>Dear ",user$Firstnames,",</p><p>Please find below the login details for <a href=\"https://mirroreum.biodiversitydata.se/\">SBDI Mirroreum</a>.</p><p><b>Username:</b> ",user$Login,"<br><b>Password:</b> ",user$Pass,"</p><p>Please contact <a href=\"https://docs.biodiversitydata.se/support/\">SBDI Support Center</a>  if you have any questions.</p><p>Best Regards,<br>SBDI</p></html>")
    print(user$Email)
    print(body)
    sendmail(user$Email, body)
  }
}
 
 
 
 
################
csv file format:
################
 
"Lastnames","Firstnames","Email","Login","Pass"
"xx","last","xx.last@gmail.com","User-xx-gmail","password-gmail"
"yy","last",",yy.last@gmail.come","User-yy-nrm","password-nrm"

```


# How to delete a Mirroreum account or Mirroreum accounts

## the user_del.sh script looks like this

### With 1 person

```
#!/bin/bash
# execute this script as super user! 
# (ie chmod +x and sudo ./scriptname.sh)
sudo deluser --remove-home firstname.last
```

## Create 2 accounts
- create user xx.yy AND xx2.yy2
- web log in as user xx.yy AND xx2.yy2 -> should work
- terminal: check for the home-directories
- delete user xx.yy AND xx2.yy2
- log in as user xx.yy AND xx2.yy2 -> should not-work
- check for the home-directories -> should not exist

### researchers.csv
- skapa 2 accounts

```
Lastnames,Firstnames,Email
xx,yy,xx.yy@gmail.com
xx2,yy2,xx2.yy2@gmail.com
```
### run parts of setup-researcher-accounts.R

#### part-1 -> out -> 'accounts/credentials.csv'

```
# setting up users

if (!file.exists("accounts/credentials.csv")) {
  students <- readLines("accounts/researchers.csv")
  # students <- c(students, "firstname,lastname,firstname.lastname@nrm.se")
  users <- read.csv(stringsAsFactors = FALSE, file = textConnection(open = "r", 
    object = gsub("\\s+", "", students, fixed = TRUE)))
  login <- paste0(gsub("\\s+", "",users$Firstnames), ".", gsub("\\s+", "",users$Lastnames))  
  #login <- sapply(strsplit(users$Email, "@", fixed = TRUE), "[[", 1)
  
  pass_url <- paste0("https://www.random.org/passwords/?num=", length(login), "&len=8&format=plain&rnd=new")
  pass <- readLines(pass_url)
  
  users$Login <- login
  users$Pass <- pass
  write.csv(users, file = "accounts/credentials.csv", row.names = FALSE)  
}
```

The file 'accounts/credentials.csv' is created -> this is the login&password for the site

``` 
"Lastnames","Firstnames","Email","Login","Pass"
-
-
```
#### part-2 -> out variable -> 'add_user' 


```
users <- read.csv("accounts/credentials.csv")

base_path <- paste0(getwd(), "/skeleton")
home_base <- paste0(getwd(), "/researchers")

add_user <- paste0("sudo useradd -m -s /bin/bash --skel ", base_path,
  " -d ", paste0(home_base, "/", users$Login),                       
  " -p `openssl passwd -1 ", users$Pass, "` ", users$Login)
```

add_user is now
```
[1] "sudo useradd -m -s /bin/bash --skel /home/rstudio/skeleton -d /home/rstudio/researchers/firstname.lastname -p `openssl passwd -1 NFzennrC` firstname.lastname"    
[2] "sudo useradd -m -s /bin/bash --skel /home/rstudio/skeleton -d /home/rstudio/researchers/firstname2.lastname2 -p `openssl passwd -1 pYGuRGhj` firstname2.lastname2"
```
#### part-3 -> create the bash_script -> 'accounts/user_add.sh'

```
header <- "#!/bin/bash
# execute this script as super user! 
# (ie chmod +x and sudo ./scriptname.sh)
"

bash_add <- paste0(header, 
  paste(collapse = "\n", add_user))

write(bash_add, file = "accounts/user_add.sh")
```

#### 'accounts/user_add.sh'

```
#!/bin/bash
# execute this script as super user! 
# (ie chmod +x and sudo ./scriptname.sh)
sudo useradd -m -s /bin/bash --skel /home/rstudio/skeleton -d /home/rstudio/researchers/firstname.lastname -p `openssl passwd -1 NFzennrC` ingimar.erlingsson
sudo useradd -m -s /bin/bash --skel /home/rstudio/skeleton -d /home/rstudio/researchers/firstname2.lastname2 -p `openssl passwd -1 pYGuRGhj` ingimar2.erlingsson2
```

#### Open the Terminal and execute 'accounts/user_add.sh' 
- rstudio@0be9d450935f:~/accounts$ ./user_add.sh 


### Check and remove the 2 accounts 

#### checking

check for the home-directories and login
- /home/rstudio/researchers/firstname.lastname         -> **WORKS!**
- /home/rstudio/researchers/firstname2.lastname2       -> **WORKS!**
- web-login to firstname.lastname -> **WORKS!** 
- web-login to firstname2.lastname2  -> 

####  removing the 2 accounts 
- using -> accounts/credentials.csv

**strip** the credentials.csv-file (empty line in the end-of-the-file)
```
"Login"
"firstname.lastname"
"firstname2.lastname2 "

``` 

run this (first create the list remove_researchers.csv, user-login does not have to be quoted)
``` 
users <- read.csv("accounts/remove_researchers.csv")
del_user <- paste0("sudo deluser --remove-home ", users$Login)

header <- "#!/bin/bash
# execute this script as super user! 
# (ie chmod +x and sudo ./scriptname.sh)
"
bash_del <- paste0(header, paste(collapse = "\n", del_user))
write(bash_del, file = "accounts/user_del.sh")

``` 

creates the accounts/user_del.sh`-file




