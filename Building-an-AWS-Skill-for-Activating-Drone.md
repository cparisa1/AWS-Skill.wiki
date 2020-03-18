# Prerequisites
* Create an Amazon developer account from [AWS Developer Account](https://developer.amazon.com/)
* An Alexa-enabled device associated with the above account
* This can be an Amazon device with Alexa, or an Alexa Voice Service (AVS) enabled device
* This can also be a virtual device like [echosim.io](https://echosim.io/welcome) or [reverb.ai](https://reverb.ai/)
* Create an AWS account from [AWS Account](https://aws.amazon.com/)
* This is required for building and hosting Lambda functions, which are required for Alexa smart skills.

# Creating the Alexa Skill
* Go to [https://developer.amazon.com/login.html](https://developer.amazon.com/login.html) and sign in
* Go to Alexa > Alexa Skills Kit (Get Started) > Create Skill
* In the Skill name: "Activate Drone"
 1. Choose a model to add to your skill -> Custom
 2. Choose a method to host your skill's backend resources -> provision your own
* Click Create Skill
* You will be navigated to Choose Template Page
* Select "Start from Scratch" Click on Choose
* This creates the skill.
 
Note the skill ID which is available under the skill name in the list of Alexa skills, in the skill's Smart Home service endpoint configuration section, and in the skill configuration's URL.
