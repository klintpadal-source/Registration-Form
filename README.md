<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8" />
        <title> RESPONSIVE REGISTRATION FORM </title>
        <meta name= "viewport" content="width=device-width, initial-scale=1.0"/>
        <link rel="stylesheet" href="style.css" />
    </head>
    <body>
        <style>
            body{
                background-image: url(huhu.jpg);
                height: 100vh;
                background-size: cover;
                background-position: center;
            }
        </style>
        <div class="container">
            <h1 class="form-title">REGISTRATION</h1>
            <form action="#">
                <div class="main-user-info">
                    <div class="user-input-box">
                        <label for="Full name">Full Name:</label>
                        <input type="text" id="fullname" name="fullname" placholder="Enter Full Name" />
                    </div>

                     <div class="user-input-box">
                        <label for="username">Full UserName:</label>
                        <input type="text" id="fullname" name="username" placholder="Enter UserName" />
                    </div>

                    <div class="user-input-box">
                        <label for="email">Email Adress:</label>
                        <input type="email" id="email" name="email" placholder="Enter Email Adress" />
                    </div>

                    <div class="user-input-box">
                        <label for="phone number">Phone Number:</label>
                        <input type="text" id="phone number" name="phone number" placholder="Phone Number" />
                    </div>

                     <div class="user-input-box">
                        <label for="password">Password:</label>
                        <input type="password" id="password" name="Password" placholder="Enter Password" />
                    </div>

                    <div class="user-input-box">
                        <label for="Confirm Password">Confirm Password:</label>
                        <input type="password" id="Confirm Password" name="Confirm Password" placholder="Confirm Password" />
                    </div>
                </div>
                <div class="gender-details-box">
                    <span class="gender-title"> Gender:</span>
                    <div class="gender-category">
                        <input type="radio" name="gender" id="male">
                        <label for="male"> Male </label>
                         <input type="radio" name="gender" id="female">
                        <label for="female"> Female </label>
                         <input type="radio" name="gender" id="other">
                        <label for="other"> Other </label>
                    </div>
                </div>
                <div class="form-submit-btn">
                    <input type="submit" value="Register">
                </div>

                *{
    padding: 0;
    margin: 0;
    box-sizing: border-box;
    font-family: sans-serif;
}

body{
    display: flex;
    height: 100vh;
    justify-content: center;
    align-items: center;
    background: url(bg-image.jpg);
    background-size: cover;
}

.container{
    width: 100%;
    max-width: 650px;
    background: rgba(0,0,0,0.5);
    padding:28px;
    margin: 0 28px;
    border-radius: 10px;
    box-shadow: inset -2px 2px 2px rgb(255, 255, 255);
}


.form-title{
    font-size: 26px;
    font-weight: 600;
    text-align: center;
    padding-bottom: 6px;
    color: rgba(232, 81, 11, 0.907);
    text-shadow: 2px 2px 2px black;
    border-bottom: solid 1px rgb(255, 255, 255);
}

.main-user-info{
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    padding: 20px 0;
}

.user-input-box:nth-child(2n){
    justify-content: end;
}

.user-input-box{
    display: flex;
    flex-wrap: wrap;
    width: 50%;
    padding-bottom: 15px;
}

.user-input-box label{
    width: 95%;
    color: rgb(219, 151, 50);
    font-size: 20px;
    font-weight: 400;
    margin: 5px 0;
}

.user-input-box input{
    height: 40px;
    width: 95%;
    border-radius: 7px;
    outline: none;
    border: 1px solid rgb(128, 128, 128);
    padding: 0 10%;
}

.gender-title{
    color: rgba(232, 81, 11, 0.907);
    font-size: 24px;
    font-weight: 600;
    border-bottom: 1px solid white;
}

.gender-category{
    margin: 15px 0;
    color: rgb(219, 151, 50);
}

.gender-category-label{
    padding: 0 20px 0 5px;
}

.gender-category label,
.gender-category input,
.form-submit-btn input{
    cursor: pointer;
}

.form-submit-btn{
    margin-top: 40px;
}

.form-submit-btn input{
    display: block;
    width: 100%;
    margin-top: 10px;
    font-size: 20px;
    padding: 10px;
    border: none;
    border-radius: 3px;
    color: rgba(219, 151, 50);
    background: rgba(133, 69, 23, 0.7);
}

.form-submit-btn input:hover{
    background: rgba(210, 85, 17, 0.886);
    color: rgb(255, 255, 255);
}

@media(max-width:600px){
    .container{
        min-width: 280px;
    }
     
    .user-input-box{
        margin-bottom: 12;
        width: 100%;
    }
    
    .user-input-box:nth-child(2n){
        justify-content: space-between;
    }

    .gender-category{
        display: flex;
        justify-content: space-between;
        width: 100%;
    }

    .main-user-info{
        max-height: 380px;
        overflow: auto;
    }

    .main-user-info::-webkit-scrollbar{
        width: 0;
    }
}


            </form>
        </div>
