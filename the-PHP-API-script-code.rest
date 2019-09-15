<?php
//this is the api of the LuLu responsive app
header("Access-Control-Allow-Origin:*");

if(isset($_GET['request'])){

$words = $_GET['request'];


	        if ($words=="Hello" || $words=="hello" || $words=="Hi" || $words=="hi"){
				$feed = "Hello There";
				echo $feed;
			}else if ($words =="Yes" || $words=="Yea" || $words=="yes" || $words=="yea")
			{
				$feed = "What can i help you with?";
				echo $feed;
			}else if ($words=="I'm ok and you"|| $words=="I'm okay and you"||
			         $words=="i'm ok and you"|| $words=="i'm okay and you"||
			         $words=="I'm ok and u"|| $words=="i'm ok n u"||
			         $words=="I'm ok n u"|| $words=="i'm ok and u"||
			         $words=="I'm k and you"|| $words=="i'm k and you"||
			         $words=="I'm k and u"|| $words=="i'm k and u"||
			         $words=="I'm k n you"|| $words=="i'm k n you"||
			         $words=="I'm k n u"|| $words=="i'm k n u"||
			         $words=="I'm fine and you"|| $words=="i'm fine and you"||
			         $words=="I'm good and you"|| $words=="i'm good and you"||
			         $words=="I'm great and you"|| $words=="i'm great and you"||
			         $words=="How are you"|| $words=="how are you"||
			         $words=="How r you"|| $words=="how r you"||
			         $words=="How are u"|| $words=="how are u"||
			         $words=="How r u"|| $words=="how r u")
			{
				$feed = "Cannot compain, how can i help you today?";
				echo $feed;
			}else if ($words=="I'm ok"|| $words=="I'm okay"||
			         $words=="i'm ok"|| $words=="i'm okay"||
			         $words=="I'm ok"|| $words=="i'm ok n u"||
			         $words=="I'm ok n u"||
			         $words=="I'm k"|| $words=="i'm k"||
			         $words=="I'm fine"|| $words=="i'm fine"||
			         $words=="I'm good"|| $words=="i'm good"||
			         $words=="I'm great"|| $words=="i'm great")
			{
				$feed = "Cool, how can i help you today?";
				echo $feed;
			}else if ($words=="what are you"|| $words=="what do you do"|| $words=="What are you"|| $words=="What do you do"||
			         $words=="describe your self"|| $words=="tell me about your self"|| $words=="Describe your self"|| $words=="Tell me about your self")
			{
				$feed = "I am just a small program with limited responses, \n".
					"designed to interact with the with anyone.";
				echo $feed;
			}else{
		echo "sorry. i do not understand";
	}

 }else{
 	echo "unauthorized access";
 }
 ?>