The dashboard is comprised of several elements. This component is one of those and handles the Profile image information for the channel. A Channel has a central page where all videos and music are listed. If the channel has a profile image, then this component will take the file, upload it storage in firebase, grab the url for location, grab a timestamp so you know when it was stored, store the url and timestamp in the database in firestore, then change the default image for profile to the uploaded image. Finally swap the add icon to a delete icon. On delete, remove all files and db entries and return the default image and upload button.

To get a good idea of how these components that deal with image storage work, have a look at the video by Net Ninja in the Traversy Media channel. [video](https://youtu.be/vUe91uOx7R0)

This component needs review to clean up the code. As of now, here is how it works. It uses two hooks that handle most of the firebase logic. The [useStorage](wiki/Hooks_useStorage) and the [[useFirestore | Hooks useFirestore]] A progress bar component. The main component has the input for the file. First lets look at the useStorage hook.





