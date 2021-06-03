``` 
//Create reference for new object
private  var reference: StorageReference {
        return storage.reference().child("image-\(Date()).jpg")
    }
    
    //MARK: upload image to storage
    func uploadImage(_ imageData: Data, completion: @escaping (URL?) -> Void) {
        let reference = self.reference
        
        //Create reference to load image data
        reference.putData(imageData, metadata: nil) {(metadata, error) in
            if let error = error {
                assertionFailure(error.localizedDescription)
                return completion(nil)
            }

            //Retrieve url to image
            reference.downloadURL(completion: { (url, error) in
                if let error = error {
                    assertionFailure(error.localizedDescription)
                    return completion(nil)
                }
                completion(url)
            })
        }
    }
```