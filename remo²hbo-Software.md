[German translation/ deutsche Übersetzung](https://github.com/cadus/remo2hbo-wiki/wiki/remo%C2%B2hbo-Software-(deutsch))
# Technical requirements
The existing software for the *signal display* of the remo²hbo - repairable patient monitoring in mobile hospital boxes is available in the following repositories:
* [Frontend (webapp) repository](https://github.com/cadus/remo2hbo_oktopus_frontend)
* [Backend (raspi-image) repository ](https://github.com/cadus/remo2hbo_oktopus_boot)


# Possible Solution Suggestions:
Please feel free to post your suggestions here or comment/post questions on existing suggestions posted by others.

## Existing Oktopus Frontend
This is the current signal display:
![Remo2hbo Oktopus Frontend](http://remo2hbo.f4.htw-berlin.de/images/remo2hbo_oktopus_frontend.png)
The frontend was created using React js. For an introduction to React see [https://facebook.github.io/create-react-app/docs/getting-started](https://facebook.github.io/create-react-app/docs/getting-started).
If you wish to work on the existing frontend, simply clone the github repository to your computer. Check to ensure that you also have [npm](https://www.npmjs.com/) – the package manager for javascript – installed. 
Any changes you then make using an editor only become effective when you build the app again using npm. You therefore have to start npm in your terminal in the directory:

`:~/remo2hbo_oktopus_frontend$ npm start`

Once you’ve made changes to the frontend, run the build:

`~/remo2hbo_oktopus_frontend$ npm run build`

Then reload the index.html in your browser to see the changes take effect.

## Existing Oktopus Backend
