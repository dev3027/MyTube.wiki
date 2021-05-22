### useStorage ###
This hook create a reference to both storage and database in firebase. Grabs the file, stores it in storage, then creates and stores the url and timestamp info in the database.

1) Here we bring in useState and useEffect from react, then the initialized imgStore - storage, db - database, and timestamp - server function from the firebase configuration file. Set up the initial state to use.

2) useEffect is used to run code at the time of component loading. _storageRef_ is a variable that grabs the file name to set the reference to the _imgStore_ which is the firebase storage bucket initialized in the config file. _collectionRef_ is setting up the database file. _'images'_ is the collection and the file or doc in images will be called _'profile'_. .put() on the storageRef and passing in the file is placing the file being uploaded in storage. The .on() method is looking at the changes in the file so we look at _'state_changed'_ and use a callback function, passing in a snapshot to create a percentage of the file uploaded so far and setting that in the setProgress state.

3) Things may not go our way, so here we chain on a function to set any error that may occur above.

4) Chaining on another function, we do a async call to wait and get the url location to the image being uploaded. Grab the timestamp and set both in the database called collectionRef. **Note** the .set() method here. Above I use .doc() to create a specific document. I could have left .doc() off, allowing firebase to auto number the doc. If not using .doc() to create a specific document then you can use .add() here instead of .set(). Lastly we set the url in state.

5) We pass in an array to keep the useEffect from falling into a loop. This useEffect will only run everytime there is a change in the file. We return the state used and export the hook.

```
1)
import { useState, useEffect } from 'react';
 import { imgStore, db, timestamp } from '../firebase/config';

const useStorage = (file) => {
  const [progress, setProgress] = useState(0);
  const [error, setError] = useState(null);
  const [url, setUrl] = useState(null);
2)
  useEffect(() => {
   const storageRef = imgStore.ref(file.name);
    const collectionRef = db.collection('images').doc('profile');
    storageRef.put(file).on(
      'state_changed',
      (snapshot) => {
        let percentage =
          (snapshot.bytesTransferred / snapshot.totalBytes) * 100;
        setProgress(percentage);
      },
3)
      (error) => {
        setError(error);
      },
4)
      async () => {
        const url = await storageRef.getDownloadURL();
        const createdAt = timestamp();
        collectionRef.set({ url, createdAt });
        setUrl(url);
      }
    );
5)
  }, [file]);
  return { progress, url, error };
};

export default useStorage;
```