The dashboard is comprised of several elements. This component is one of those and handles the Profile image information for the channel. A Channel has a central page where all videos and music are listed. If the channel has a profile image, then this component will take the file, upload it storage in firebase, grab the url for location, grab a timestamp so you know when it was stored, store the url and timestamp in the database in firestore, then change the default image for profile to the uploaded image. Finally swap the add icon to a delete icon. On delete, remove all files and db entries and return the default image and upload button.

To get a good idea of how these components that deal with image storage work, have a look at the video by Net Ninja in the Traversy Media channel. [video](https://youtu.be/vUe91uOx7R0)

This component needs review to clean up the code. As of now, here is how it works. It uses two hooks that handle most of the firebase logic. The [useStorage](https://github.com/dev3027/MyTube/wiki/Hooks---useStorage) and the [useFirestore](https://github.com/dev3027/MyTube/wiki/Hooks---useFirestore). A progress bar component and of course the main component has the input for the file.

This component houses two function. One to delete the image and database information and one to review the file and ensure it is usable.

We use various different states. The first line here is not state, I am using the useFirestore hook to bring in that docs array which I will use to trigger different views. The showDiv state is used to either display a div or not. file is used in the function that reviews the file type, passed to the progress bar, and displays the file name during upload. error is used to display the file type error caught during upload.

```
  const { docs } = useFirestore('images');
  const [showDiv, setShowDiv] = useState(false);

  const [file, setFile] = useState(null);
  const [error, setError] = useState(null);
```

### onChange ###
This function looks at the file being uploaded and compares it to the array of approved types. If it finds a match then everything progresses, if not then it sets a error. After everything is good, we set showDiv to true and show the div showing the file name, error message, and progress bar.

```
  const changeHandler = (e) => {
    const types = ['image/svg', 'image/png', 'image.jpeg', 'image/jpg'];

    let selected = e.target.files[0];
    if (selected && types.includes(selected.type)) {
      setFile(selected);
      setError('');
    } else {
      setFile(null);
      setError('Please select a approved file type.');
    }
    setShowDiv(true);
  };
```

### Delete ###
This function deletes the image from storage and the profile doc. I need to test if this event needs to be here. I was getting a refresh while troubleshooting. First I am getting a hold of this image in storage using the url in the database, then deleting that image in storage. With that image gone, I grab the profile doc in the images collection which includes the timestamp and url, and delete it. Here I am sending a log once complete or catching and logging any error. Set the showDiv to false to reset the ui.
```

const deleteFile = (e) => {
    e.preventDefault();

    const imgRef = imgStore.refFromURL(docs[0].url);
    imgRef.delete();

    db.collection('images')
      .doc('profile')
      .delete()
      .then(() => {
        console.log('Profile doc is deleted');
      })
      .catch((error) => {
        console.error('error on delete doc', error);
      });
    setShowDiv(false);
  };
```

This project uses styled-components and so, I have removed the names and am using the jsx. This component is broken into two sections, upper and lower. In this upper section I am looking at docs from the useFirestore hook. If it is empty, then there is no image to display so I should show the default housed in the images folder in the public directory. If the default image is shown then I need to add a button to upload the file. So if state showDiv is false then show the input. I am using the label to design it as a button. If however there is a image uploaded, then docs will have a length and I grad that url, which is the first in the array from the useFirestore hook, and show it. If I am showing a uploaded image then I need to display the delete button.

The next div is the info tag that is beside the profile image, off directly to the right.

In the lower section, if the file is uploaded and complete, then I give a complete message. I determine this with the docs length. If the file is being uploaded then I show the file name, the progress bar, or the error. Refer back to setting the state of showDiv in the onChange and deleteFile functions.

```
<> 
    <div>
      <form>
        <div>
          {!docs.length ? (
            <>
              <img
                src='/images/Ellipse60.png'
                alt='portfolio p n g at 200 pix by 200 pix'
              />
              {!showDiv && (
                <>
                  <label>
                    <input
                      type='file'
                      onChange={changeHandler}
                      aria-label='Background Image for channel page'
                    />
                    <span>+</span>
                  </label>
                </>
              )}
            </>
          ) : (
            <>
              <img
                src={docs[0].url}
                alt='portfolio p n g at 200 pix by 200 pix'
              />
              <icon onClick={deleteFile} />
            </>
          )}

          <div>
            <span>Portfolio Image</span>
            <span>200px X 200px</span>
          </div>
        </div>

        <div>
          <div>
            {showDiv && (
              <>
                <div>
                  {docs.length >= 1 ? (
                    <h4>Upload Complete</h4>
                  ) : (
                    <>
                      {error && <div className='error'>{error}</div>}
                      {file && <div>{file.name}</div>}
                      {file && <ProgressBar file={file} setFile={setFile} />}
                    </>
                  )}
                </div>
              </>
            )}
          </div>
        </div>
      </form>
    </div>
  </>
```




