# Text Prediction Pipeline
File Changes:

| File Name | Description |
| ----------- | ----------- |
| server/dependency.py | Added Text_collection & UniversalMLText Object |
| server/db_connection.py | Added text_collection functions |
| server/routers/prediction.py | Added endpoint predict, get result, and store result |
| server/prediction_worker/utility/main.py | Updated predict function where takes either image or text |

## Server/prediction.py
### Predict Function for text
Summary: This is an endpoint at ```localhost:5000/model/text/predict```, which receives a list of text files and predict using given models, then store UniversalMLText object in the text_collection

Params:
* text_files: A list of txt files, currently has to be a '.txt' file which contains information that needs to be predicted
* models: A list of strings which are model names
* current_user: the username of the current user
* author: list of string, authors of this text file, default empty
* audience: list of string, audiences of this text file, default empty
* text_source: list of string, that describes where this text is from, default empty
* time_stamp: list of string, different time stamps for this piece of text
* sequence_id: a string, id used to link with other uploaded files

Return:
Dictionary with key "text", value is a list of hashes for different files, example below: 
```
{
   "text": [
       "bd931a6a2262fbab85c18b5a9bfa5a78",
       "cd931a6a2widjfidf5c18b5a9bfa5a78"
   ]
}
```


```python
@model_router.post("/text/predict")
def create_prediction_on_image(text_files: List[UploadFile] = File(...), 
                                models: List[str] = (), 
                                current_user: User = Depends(current_user_investigator),
                                author: List[str] = [], audience: List[str] = [], text_source: List[str]=[],
                                time_stamp: List[str] = [], sequence_id: str = None
                                ):
    """
    Create a new prediction request for any number of text files
    """
    # Start with error checking for the model list
    if not models:
        return HTTPException(status_code=400, detail="You must specify models to process images with")

    invalid_models = []
    for model in models:
        if model not in settings.available_models:
            invalid_models.append(model)

    if invalid_models:
        error_message = "Invalid Models Specified: " + ''.join(invalid_models)
        return HTTPException(status_code=400, detail=error_message)
    
    # Now we must hash each uploaded image
    # After hashing, we will store the image file on the server.

    # !!!!WARNING no buffur size here, may need based on the file size
    hashes_md5 = {} # hash md5 based on the text
    
    # Read from file and parse the file into string of text
    # Sign each text a hash_md5, and store the information on the server
    for text_file in text_files:
        file_name = text_file.filename
        file = text_file.file
        data = file.read() # a string of the text
        md5 = hashlib.md5()
        if not data:
            break
        md5.update(data)
        
        # Give a unique id to this file, and make sure no same id in db
        # Hash_md5 prevents duplicate objects
        hash_md5 = md5.hexdigest()
        hashes_md5[file_name] = hash_md5

        if get_text_by_md5_hash_db(hash_md5):
            text_object = get_text_by_md5_hash_db(hash_md5)
        else:  # If image does not already exist in db
        
            # Create a UniversalMLImage object to store data
            text_object = UniversalMLText(**{
                'file_names': [file_name],
                'hash_md5': hash_md5,
                'users': [current_user.username],
                'text_content': data,
                'author': author,
                'audience': audience,
                'text_source': text_source,
                'time_stamp': time_stamp,
                'sequence_id': sequence_id,
                'models': {}, # ML model results
                'user_role_able_to_tag': ['admin']
            })

            # Add created text object to database
            add_text_db(text_object)
        
        # use each model to predict image or text
        for model in models:
            dependency.prediction_queues[model].enqueue(
                # hash = hash_md5, prediction_identifier = new_filename, model_type = "text"
                'utility.main.predict_model', hash_md5, data, job_id=hash_md5+model+str(uuid.uuid4())
            )

    return {"texts": [hashes_md5[key] for key in hashes_md5]}
```