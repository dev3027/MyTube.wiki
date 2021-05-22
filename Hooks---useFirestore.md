### useFirestore ###
This hook takes in the collection, sorts the results by timestamp, creates a variable and passes in the individual documents (records) and assigns an id tag to the id of the record (document) and puts that array in state.

1) Here we bring in useState and useEffect from react, then the initialized db - database from the firebase configuration file. Set up the initial state to use.

2) useEffect will run on component loading. It looks at the collection being passed in, .orderBy() looks at the createdAt property (timestamp) and sorts it in descending order. .onSnapshot() gives a callback that takes in the snapshot, creates an array called documents, and uses .forEach() to grab each record (document) and pushing them into the array called documents. .forEach() also take a callback function. It spreads in the data in each record (document) with ...doc.data(), then tags the record (document) id with id:.
3) Put the documents (array of records) into state with setDocs(documents), and return the docs (state).

```
1)
import { useEffect, useState } from 'react';
import { db } from '../firebase/config';

const useFirestore = (collection) => {
  const [docs, setDocs] = useState([]);
2)
  useEffect(() => {
    const unsub = db
      .collection(collection)
      .orderBy('createdAt', 'desc')
      .onSnapshot((snapshot) => {
        let documents = [];
        snapshot.forEach((doc) => {
          documents.push({ ...doc.data(), id: doc.id });
        });
        setDocs(documents);
      });
3)
    return () => unsub();
  }, [collection]);

  return { docs };
};

export default useFirestore;
```