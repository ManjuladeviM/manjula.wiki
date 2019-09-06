# **MEAN Stack **
The term [MEAN Stack](https://www.gangboard.com/app-programming-scripting-training/mean-stack-traininghttps://www.gangboard.com/app-programming-scripting-training/mean-stack-traininghttps://www.gangboard.com/app-programming-scripting-training/mean-stack-training) refers to a collection of JavaScript-based technologies used to develop web applications. MEAN is an acronym for MongoDB(Database), ExpressJS(Web Framework), AngularJS(Front-end Framework) and Node.js(Application Server. From client to server to database, MEAN is full stack JavaScript.Best choice about MEAN Stack Online Training.
## **Object of MEAN**
The accentuation is on structure a straightforward application as opposed to bringing a profound jump into specialized detail for every innovation. Ideas are acquainted when required with connections with additional data gave, should you wish to go off and read more. 

The goal is to make an application utilizing the MEAN stack by composing as meager code as could be expected under the circumstances and taking an abnormal state perspective on the key segments en route. We're going to remain on the shoulders of monsters and use whatever number deliberations and formats as would be prudent.
## **Approbation **
**M is for MongoDB **
MongoDB is an open-source, report situated database structured in light of both versatility and designer readiness. Rather than putting away your information in tables and lines as you would with a social database, in MongoDB you store JSON-like records with dynamic constructions. 
**E is for ExpressJS **
 Express.js is a Node.js web application server structure, intended for structure single-page, multi-page, and half breed web applications. It is the accepted standard server structure for node.js. 
**An is for AngularJS **
AngularJS is an auxiliary structure for dynamic web applications. It gives you a chance to utilize HTML as your format language and gives you a chance to stretch out HTML's linguistic structure to express your application's parts obviously and compactly. Precise's information authoritative and reliance infusion dispose of a great part of the code you would somehow need to compose. 
 
**N is for NodeJS **
nodejs.org. Node.js is an open-source, cross-stage runtime condition for creating server-side web applications. Node.js applications are written in JavaScript and can be kept running inside the Node.js runtime on OS X, Microsoft Windows, Linux, FreeBSD, NonStop, IBM AIX, IBM System z, and IBM.
Utilizing the code 
I have the Main registry named MeanApp. This root registry contains diverse sub-indexes, I'll depict some principle registries. 
1) Angular will contain three other sub-catalogs, Controllers for rakish controllers, Modules and Models. 
2) The public will contain all javascript libraries. 
3) Routes will contain expressjs programming interface's which will deal with solicitation and will interact with MongoDB. 
4) Views will contain every single regarded see in their regarded organizers. 
On the root organizer, I am utilizing server.js for my startup record. So how about we begin it. For introducing other open-source libraries into your application you simply need to introduce them through npm bundle supervisor. utilizing order npm introduce [package] - spare 
You have to run the following direction so as to introduce required instructional exercise bundles 

•	npm introduce express - spare 
•	npm introduce way - spare 
•	npm introduce morgan - spare 
•	npm introduce treat parser - spare 
•	npm introduce body-parser - spare 
•	npm introduce bcrypt-nodejs - spare 
•	npm introduce visa - spare 
•	npm introduce visa neighborhood - spare 
•	npm introduce express-session - spare 
•	npm introduce mongoose – spare


Let's create your backend with node.js
Create new routes from authentication requests with name authentication.js in Routes fold

•	var express = require('express');
•	var router = express.Router();
•	module.exports = function(passport){
•	//sends successful login state back to view(angular)
•	    router.get('/success',function(req,res){
•	           res.send({state: 'success', user: req.user ? req.user: null});    
•	    });
•	//send failure login state back to view(angular)
•	    router.get('/failure',function(req,res){
•	res.send({state: 'failure',user:null,message:"Invalid username or password"});
•	    });
•	    //login requeset
•	router.post('/login',passport.authenticate('login',{
•	        successRedirect: '/auth/success',
•	        failureRedirect: '/auth/failure'
•	    }));
•	//signup request
•	    router.post('/signup', passport.authenticate('signup', {
•	        successRedirect: '/auth/success',
•	        failureRedirect: '/auth/failure'
•	    }));
•	//logout request
•	    router.get('/signout', function(req, res) {
•	        req.session.user = null;
•	        req.logout();
•	        res.redirect('/');
•	    });
•	return router;
•	}
Create router.js in the same folder.

•	var express = require('express');
•	var router = express.Router();
•	var mongoose = require( 'mongoose' );
•	
•	router.get('/',function(req,res,next){    
•	    res.render('Starter',{title:"Super App"});    
•	});
•	
•	module.exports = router;

 
**Conclusion**
MEAN Stack developer demand is quite low in India but there is high demand for Angular JS developers for front-end developer profile and Node JS developers for backend profile. There is also high demand for NoSQL database knowledge people like MongoDB. But as a MEAN Stack developer the demand is low.So We Learn [MEAN Stack Online Training](https://www.gangboard.com/app-programming-scripting-training/mean-stack-training) for grate future .
