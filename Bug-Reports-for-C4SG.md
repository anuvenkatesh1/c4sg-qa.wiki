# [10/31/2017][4:30pm] New User Registration Issue
## Description:
New user registration with an invalid email address (any invalid format with '@') does not throw error message but redirects to Home Page instead.

#### Steps to Recreate:
1) Go to homepage (http://dev.code4socialgood.org/) 
2) Click on Log In/ Sign Up
3) Enter an invalid email address such as test@gmail.co, test@gmailcom.
4) Enter any password
5) Click Sign Up
6) Click OK in the Alert box that follows

#### Expected Result:
'Invalid email address' error message should be displayed.

#### Actual Result:
The user is getting registered and redirected to Home page. 

#### Notes: 
* Upon verification of the this email address registration by trying to sign up again with this invalid email address, 'The User already exists' error message is thrown confirming that this invalid email address got registered. 
* Invalid email addresses without '@' don't get registered though and an "invalid' email address' message is thrown in such cases.

[Video recording of error](https://github.com/anuvenkatesh1/c4sg-qa/blob/master/c4sg_newuser_invalidEmail_error.mp4)
***
# [11/01/2017] [4.00 pm] 'Forgot Password' functionality issue 1
## 'Forgot Password' with an invalid email address does not throw an error.

#### Steps to Recreate:
1) Go to App Home Page (http://dev.code4socialgood.org/)
2) Click on Login/SignUp	
3) Enter an invalid email address. (testgmail.com or test@gmai.co)
4) Click on the 'Forgot Password' link

#### Expected Result
An invalid email address error should be thrown

#### Actual Result
A password reset link was sent to your email message is displayed.

[Video recording of error](https://github.com/anuvenkatesh1/c4sg-qa/blob/master/c4sg_forgotPW_invalidEmail.mp4)
***
# [11/01/2017] [4.00 pm] 'Forgot Password' functionality issue 2
## Clicking on 'Forgot Password' with an unregistered email address is expected to throw a 'User doesn't exist' error message. Instead it displays the message that a 'Password reset link has been sent'.

#### Steps to Recreate:
1) Go to App Home Page (http://dev.code4socialgood.org/)
2) Click on Login/SignUp	
3) Enter an unregistered email address. (tester@gmail.com)
4) Click on the 'Forgot Password' link

#### Expected Result
'User doesn't exist' error message is expected.

#### Actual Result
'A password reset link was sent to your email' message is displayed.

[Video recording of error](https://github.com/anuvenkatesh1/c4sg-qa/blob/master/c4sg_forgotpw_unregisteredEmail.mp4)
***
# [11/03/2017][3:00 PM] Share Project Details via Email error
## Sharing a project's details via Email opens to a blank page.
#### Steps to recreate
1) Go to App Home Page (http://dev.code4socialgood.org/)
2) Click on 'Projects' in the top navigation
3) Click on a random project link
4) Click 'Share'
5) Click on the 'email' icon

#### Expected Result
Open the default email application

#### Actual Result
Opens to a blank page

[Video Recording of the error](https://github.com/anuvenkatesh1/c4sg-qa/blob/master/c4sg_shareProj_email.mp4)
