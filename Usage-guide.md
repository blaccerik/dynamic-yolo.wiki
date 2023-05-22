### Guide:

## 1. Create a user.
<details><summary>Click to expand</summary>  

- Users are used to track annotation owners
- go to http://localhost:5000/swagger/#/User%20Requests/post_users  

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/61302483-aece-4f3f-9cf2-767b227dd75a)


- click "Try it out"  

 
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/d83aaa2f-786c-43b5-939f-3011fb7d8f52)


- modify the name to your liking  

 
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/752c4cec-78ad-4c36-bfac-e3e6c7f58bb0)


- click "Execute"  

 
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/3b82c66c-961a-4464-8a42-a75345bcf1e6)


- if you scroll a bit down you should see something like this.

 
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/6cb172b6-cf84-481b-8993-da63afc20369)


- now you have created a user. If want to do the same via terminal you can use curl. Example can be found in the response
</details>

## 2. Create a project.   
<details><summary>Click to expand</summary>  

- Projects are used to track images, models and annotations.
- go to http://localhost:5000/swagger/#/Project%20Requests/post_projects

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/9c2c1964-9369-432d-952b-0fdcdb530758)


- give your project a name and change its initial settings to your liking. Its important that these settings are set correctly as current system doesn't support changing them when models have been trained.
- "initial_model" - initial yolo backbone file name. Values can be: "yolov5n", "yolov5s","yolov5m","yolov5l","yolov5x"
- "max_class_nr" - maximum number of different classes/objects your model is going to be detecting
- "img_size" - image size when its going into the model. Database can still hold larger images

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/77c07f5e-11ac-48de-86a9-f11324229d4d)


- execute the request and you should see something like this  

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/336dd757-c704-4eb9-bc1e-3d26e0277ca2)


- Each project is given a unique id when its created. In this case it was 10.

</details>

## 3. Change/View settings.   
<details><summary>Click to expand</summary>  

- to view settings go to http://localhost:5000/swagger/#/Project%20Requests/get_projects__project_id__settings

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/46285e13-cc31-42b0-b32e-b1dd9d656f57)


- enter the project id we got from earlier and click execute

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/a0b464da-6f8e-41aa-a048-f44f1b026512)


- "epochs" - number epochs you want 1 training session to last  
- "batch_size" - batch size when training and testing the models, larger batch size trains faster but needs more gpu memory  
- "img_size" - image size you want your models to use 
- "max_class_nr" - number of classes this project supports 
- "initial_model" - model size which is going to be used for this project
- "train_ratio" / "val_ratio" - when uploading data then there is a option to let the system decide how to split data. These values are percentages which tell the system where to split. Rest of the data goes to "test"

- "always_check" - if this is true then before every training session system uses previous model to go through every image in the database which is related to that project. It is used to skip high confidence images from being used in the training session which saves time. Its only recommended to turn on when model has trained some time because new model don't skip that many images
- "check_size_difference_threshold" - maximum size difference for human and model made annotations. When system is checking an image its generating model made annotations. These are compared with human made ones. If the sizes of the annotations are too different then that annotation is flagged as "error". If image has too many errors then that is used in new training session
- "check_size_difference_threshold" - same as "check_size_difference_threshold" but for annotations it uses their center point to find if they should be flagged as "error".
- "check_error_amount_threshold" - Maximum number of "errors" that are allowed per image. If image has 10 human annotations then with a value of 0.1 only 1 "error" can be made. If more are made then that image is used in training
- "min_confidence_threshold" - Confidence value models needs to surpass to read region as detection (yolov5 detect.py conf-thres). This is used when selection images for new training session.
- "min_iou_threshold" - IOU value models needs to surpass to read region as detection (yolov5 detect.py iou-thres). This is used when selection images for new training session.

- "always_test" - if this value is true, then every time training session ends the new model is tested with the test dataset.
- "maximum_auto_train_number" - maximum number of time system can automatically retrain project
- "minimal_map_50_threshold" - Threshold for map50 metric on the test dataset. If the model doesn't surpass this value then that model is re queued for another training session until it does. If value is 0 then autotrain is turned off for this value.
- "minimal_map_50_95_threshold" - Threshold for map50-95 metric on the test dataset. Does the same thing as minimal_map_50_threshold but with map50-95
- "minimal_precision_threshold" - Threshold for precision metric on the test dataset.
- "minimal_recall_threshold" - Threshold for recall metric on the test dataset

- "use_ram" - if this is true then that project uses ram to store images when training. This can speed up training, but at the cost of ram. If project has a lot of images its recommended to keep this false
- "freeze_backbone" - freezes yolov5 model backbone. It can speed up training, but at the cost of model accuracy.
- "devices" - select which gpu devices to for that project. If you wish to use multi gpu training then set this value to "1,3" (or whatever gpu devices you wish to use). Keep in mind this setting was not tested fully as authors didnt have multiple gpus :disappointed: 

- If any of the settings are not to your liking then most of them can be changed at http://localhost:5000/swagger/#/Project%20Requests/put_projects__project_id__settings
- Keep in mind that not all settings can be changed.

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/f5a2f685-6c0e-405d-8fc6-de7cf5ac3231)

- You dont need to change all the settings at once

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/1ef5f5ae-37d9-4e53-bf30-8b50ace59f63)
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/706970fe-e41c-45cd-9235-79ad09db79d5)


- lets view the settings now

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/2e49167f-e519-48c6-9450-233cc28d9cc3)


- as you can see "epochs" have been changed
</details>

## 4. Uploading data.   
<details><summary>Click to expand</summary> 

- go to http://localhost:5000/swagger/#/Project%20Requests/post_projects__project_id__upload

- fill in the request body and project_id  

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/4b0df274-f74b-4a05-8c5f-2c0f3281780f)


- "split" - When uploading data to project its necessary to tell the system which subset the uploaded data is going to belong. Allowed values are: "train", "test", "val" and "random". If you select random then the system splits the data it self.

- To upload data click the "Add string item" 

 
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/2f87d713-c1e9-40b2-b2ee-a97cdb361de9)


- then choose your file

  
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/bac11fc0-5e89-4c61-bf55-3bc7cccff058)
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/f51abbfc-beb5-4b6c-b5fe-88a2caf0cf39)


  

- to add more data click "Add string item" and start over

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/e2490c49-a1a3-45c1-930c-9d6be8b26ea2)


- Adding images 1 by 1 is tedious so you can also upload zip files
- Currently only tar.gz files are accepted
- Example tar can be found at https://drive.google.com/file/d/1OiuO67zMPZy3ZQx3YyR18T5qzk9h8kqX/view?usp=sharing

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/c6451bdf-3381-491b-b0fe-d056cc9763dc)


- Its required that image and its annotation txt file share the same name. This way app can make a relation between them. 
- Currently only jpg and png images can be uploaded. If image is missing its annotation file then that image is marked as failed and is not uploaded to the selected project but is still uploaded to the database. 
- You need to provide txt later for that image if you want it to be used in that project. Also even if image doesn't have any annotations its still required to upload empty txt file.
- When images are uploaded app should give you a following feedback

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/c491ff52-945d-4e24-9273-4816454f2740)


</details>

## 5. Training a model.   
<details><summary>Click to expand</summary>  

- Projects can only starts training a model when both train and val datasets are uploaded. If user has set "always_test" to true then test dataset is also needed before training session can begin.
- Currently only 1 image from all is required. 
- Once all datasets are uploaded then that project can be used in training
- Projects are trained 1 by 1 and while one is training rest wait in a queue
- Projects are only added to queue when data is uploaded to **train** dataset or added there manually. 

</details>

## 6. Project overview.   
<details><summary>Click to expand</summary> 

- go to http://localhost:5000/swagger/#/Project%20Requests/get_projects__project_id_
- and enter your project id  

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/064ddff0-8436-4b88-9b16-2db853ee22f9)
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/b20c5a2e-c21c-4e13-b165-e37e4c9dffa5)



- Response body has simple overview data about the project  
- Since that project only had val images it didn't start training yet  
- Lets upload train images to the project and see the response again  

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/aabafc7d-0a82-4664-864a-e6641085113a)


- As you can see now status is "busy". This mean that project is training  
- since there aren't many images and we set "epochs" to 1 then it should't take long
- After some time it'll go back to "idle" status  

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/de7e6bb2-37d1-4697-8780-77a2683268a2)


</details>

## 7. Project state is in "Error"   
<details><summary>Click to expand</summary>  

- When you use the app there can be a time when projects can go into "error" state
- This means something went wrong while training / testing the model. Most likely gpu ran out of memory, or when "use_ram" option is on then out of ram
- Lets recreate error state
- I have set batch size higher than I know my gpu can handle

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/98d13622-f5b9-4332-91e1-d3baa19b5110)


- Now I'll add this project to queue manually with the task "train"

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/a95a5108-1e26-49e1-b4e0-d3dd3c15da48)


- Project is currently busy

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/92519553-f77f-44af-8226-0498ae02f29d)


- After some time it went into "error" state

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/53c3cd9a-cb47-483b-8c1a-8be7a606cbe4)


- Projects in "error" state don't retrain models, but they can still be updated with new data
- Only way to fix this is to change settings and lower "batch_size"

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/01ab10d6-cdbd-44eb-92a2-786a285aa8c8)


- After that project state changes

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/22f8b5f2-919a-4f47-8577-c45a540d3c5b)


- Lets add it back to queue

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/2f9ef0e2-b090-42d4-bb1d-1d290001d902)


- And wait

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/e785b56c-39d2-49c8-a2d8-936655f3666f)


</details>

## 8. Queue.   
<details><summary>Click to expand</summary>  

- go to http://localhost:5000/swagger/#/Queue%20Requests/get_queue
- and click execute

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/77db0bf3-aa32-4537-a75e-e03377e166eb)


- you can see the current queue. As you can see its empty
- go to http://localhost:5000/swagger/#/Queue%20Requests/post_queue

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/9ee9e780-8b65-4335-bfb0-d9868511a4c7)


- "tasks" - there are 3 tasks a project can do. 
- "train" - trains new model for that project
- "test" - uses latest model to test it with test dataset
- "check" - goes through train dataset and checks is with current model. Its used to generate data about the dataset (error count etc) and if "train" is also used then skips high confidence images
- there can be multiple tasks per queue entry.

</details>

## 9. Models.   
<details><summary>Click to expand</summary>  

- go to http://localhost:5000/swagger/#/Project%20Requests/get_projects__project_id__models
- enter project id and query parameters  

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/af2088cc-2fbb-4d7e-921d-48d991b49c2e)
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/8ae7d8f3-e823-4f6c-ba8a-eb1fd93dd2a7)


- here we can see general info about the model
- to see more go to http://localhost:5000/swagger/#/Models%20Requests/get_models__model_id_
- and enter a model id, lets use id 39  

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/ecfc95ac-500c-4ad1-9f6d-a5de161e1b43)


- it shows all the images, epochs and results about the model
- if you wish to download this model go to http://localhost:5000/swagger/#/Models%20Requests/get_models__model_id__download
- and enter the model id  

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/d37117a6-2c9c-492d-ad9b-67f1f8660050)

- it will generate a link for you to download this model

</details>

## 10. Results.   
<details><summary>Click to expand</summary>  

- in the previous step we saw that the model 39 had 1 result (id 328)
- do get general view of results go to http://localhost:5000/swagger/#/Results%20Requests/get_results
- and modify query parameter to your liking

![image](uploads/91319abd84205cf421555b226782d66e/image.png)
![image](uploads/8dccd4800e57bb58f04a513174055072/image.png)

- to get more detailed view go to http://localhost:5000/swagger/#/Results%20Requests/get_results__result_id_
- and enter result id

![image](uploads/19295f5d06bcce28ebae9f74df534213/image.png)


- here we can see all metric, losses and ap (average precision) per class
- since this results was generated using val dataset we also see epoch nr

</details>

## 11. Images.   
<details><summary>Click to expand</summary>  

- to view data about projects images go to http://localhost:5000/swagger/#/Project%20Requests/get_projects__project_id__images

![image](uploads/f0f62eb3a8e0abbe27becf1c500801d0/image.png)
![image](uploads/bcad3dfeab138865e9382bfbd9257ca3/image.png)


- there you can see a list of images and data about them, like which models they have helped train, which annotations are related to them and which subset they belong in
- to view to image you can go to http://localhost:5000/swagger/#/Images%20Requests/get_images__image_id_

![image](uploads/c2f6fad2e9c43d096e7556360312c216/image.png)

- lets enter a image id

![image](uploads/742a1fcddd6b8bd1741cb46d047e8f7f/image.png)

- normal image

![image](uploads/4d779b2bfdbdd632f115f74014b62a0e/image.png)

- there are different query parameters
- "error_id" - only show certain error 
- "show_annotation" - show human made annotations
- "model_id" - show all annotations made by a certain model. You can also enter "latests" to use latest model in that project or "all" to show all model annotations at once. 
- lets set "show_annotation" to true

![image](uploads/935db8c6805d6547dd578aa004fec891/image.png)
![image](uploads/450aa07e1a0cefe9ddfc7d5825cc902f/image.png)

- each bounding box has class id (first number) and annotation id (second number)
- if we wish to see names of objects we need to upload classes to project
- this can be done at http://localhost:8080/swagger/#/Project%20Requests/post_projects__project_id__upload_classes

![image](uploads/12ab60a3da3e9c8c617cc6fb4fe5cf85/image.png)

- we need to upload a txt file with all the classes explained like so

![image](uploads/f602817ff904ec13b8f8f175191b83ee/image.png)

- once we have uploaded it lets see the same image again with "show_annotation" true

![image](uploads/ed42318d98385118d9957b324e8328de/image.png)

- now there are names for class ids. Now its more human readable
- if this image's project has "always_check" setting set to true and we have a trained it with it or we have manually added project to queue with task "check" then there is data about its errors in the database. 
- If we set "model_id" to "all" we can see them all

![image](uploads/28058625c86b6a0fde79af3641869772/image.png)
![image](uploads/2384eaea0e16a4f9e97dda4467224779/image.png)

- as you can see there is a lot of data so lets same thing but use "latest"

![image](uploads/dcf497248c5f0b822b5e2c8faaccaf6c/image.png)
![image](uploads/1d9e179d53c51b0cfa7477eaabeffb63/image.png)

- all the green boxes are human made annotation that the model managed to find succesfully
- all the yellow ones are which model didn't find or had a mismatch (size / class was too different)
- all the red ones are boxes model found but human didn't. It can can mean that there is a annotation there which humans missed or there is a human made annotation there but model's one was too different. Red boxes also a have a third number which shows the confidence of the annotation
- if we only want to see error we can turn "show_annotation" off or if we only want to see specific error we can set "error_id" to it
- to get this info in json go to http://localhost:5000/swagger/#/Images%20Requests/get_images__image_id__errors
- and enter image id

![image](uploads/fc03e5438009f7be4c410c7bdd71fb8b/image.png)
![image](uploads/f52858674d0a4235150f3865627852e2/image.png)
![image](uploads/97f9a16d5b4446b4993501d275efa6f2/image.png)

"missing_human_annotations" - shows all model made annotations that didnt match to any human made ones
"missing_model_annotations" - shows all human made annotations that human didnt see
"human_made_annotations" - shows all human made annotations
"mismatch" - shows 1 model and 1 human annotations that were close enough but there was a mismatch in position, size or class id

</details>

## 12. Annotations.   
<details><summary>Click to expand</summary>  

- to view projects annotations you can go to http://localhost:5000/swagger/#/Project%20Requests/get_projects__project_id__annotations

![image](uploads/f9a412cd7333918a30fc67d292af17ca/image.png)
![image](uploads/246e716c6788ba56c8e77879b67cdc37/image.png)

- here you get general info about annotations
- to see more go to http://localhost:5000/swagger/#/Annotations%20Requests/get_annotations__annotation_id_

![image](uploads/a79c6edd3b1f89c8c74f895b5a1d68cb/image.png)
![image](uploads/810d8085a5814567c91688fb08be1b28/image.png)

- if we wish to edit a annotation we can do that here http://localhost:8080/swagger/#/Annotations%20Requests/put_annotations__annotation_id_

![image](uploads/689a96ad572ad2552ac9ad2124f81d00/image.png)
![image](uploads/a37c9f32344c37442a04dc77acb09e35/image.png)

- lets see if it worked

![image](uploads/9c42c4ee8f730ab8fcf3f7c0a55c4789/image.png)

- if we want to remove an annotation we can to that here http://localhost:8080/swagger/#/Annotations%20Requests/delete_annotations__annotation_id_

![image](uploads/c7643f564576367acaf91644d9e8a0b3/image.png)
![image](uploads/aaba81f8f832f8a5e96aff38fc04911d/image.png)

- and if we search it

![image](uploads/760fddc6a7c3ff70dbb6f289c5be8f8a/image.png)

- we can also manually add annotations here http://localhost:8080/swagger/#/Annotations%20Requests/post_annotations

![image](uploads/c24b4178a8a11a975ce66d9fd208b05e/image.png)
![image](uploads/ba6dee1e243d0f0d3fd6244db84c0669/image.png)

- and if we search it

![image](uploads/bb691cee8e7ab1c39183e2b86ce8b8b0/image.png)

</details>

## 13. Errors (not project state).
<details><summary>Click to expand</summary>  

- If project has been "checked" meaning it has "always_check" true or user has manually added it to queue with task "check" then it generated data about the errors
-  we can see that data at http://localhost:8080/swagger/#/Project%20Requests/get_projects__project_id__errors

![image](uploads/37da51d5f88a36160ab560a1076a625b/image.png)
![image](uploads/ac6084981c219424fff8abbc73080c41/image.png)

- here we see a list of potential errors
- they are sorted using the weights in the project settings. Currently we used the default ones. The ones at the top are most likely to be errors
- we can see them closely at http://localhost:8080/swagger/#/Images%20Requests/get_images__image_id_

- lets enter image_id and error_id

![image](uploads/f5dbd6c4cc31018401cdf7f0a82d9237/image.png)
![image](uploads/b9d9fd456a9ee3d3ba327d1c3f132cf5/image.png)

- yellow one is human made and as we can see its wrong
- we can use the /annotations get, put, delete, post to write changes or we can use http://localhost:8080/swagger/#/Annotations%20Requests/post_annotations__annotation_error_id_

![image](uploads/26da27fb25e0ebf66a59c3682a7525b2/image.png)

- here we only need to enter error id (38256), and "keep" value. "keep" has 4 different values
- "model" - you wish to keep the model made annotation and if there is a human one then delete it
- "human" - you wish to keep human annotation and if there is remove model made one
- "both" - you wish to keep both human and model ones
- "none" - both human and model ones are wrong
- since we saw that model was correct we need to keep model one
- but first lets see the image with only human annotations

![image](uploads/7cca68d812701b3e2dba5de0f336c6e7/image.png)

- there we can see that the gray car hasn't been annotated

![image](uploads/a0890fa81cb9d6595aa735469814669b/image.png)
![image](uploads/c22a6eda6aaa17c688d4dc3a70f64ff4/image.png)

- now lets see image again

![image](uploads/a0667ef500a889bc1163d319c3714874/image.png)

- as you can see changes were written

</details>


## 14. Uploading a model.
<details><summary>Click to expand</summary>  

- If there is a need to upload a trained model into the system then it can be done at http://localhost:8080/swagger/#/Models%20Requests/post_models__project_id_

![image](uploads/2e2277c78b0302942572948746de06b5/image.png)

- only pytorch models can be uploaded. 
- before we upload lets see project overview

![image](uploads/badfb60a3303b237a419d96fabe71f7b/image.png)

- there you can see latest model is 5
- now if we upload a new model

![image](uploads/1d3ae1eb162e8f4bcfa27f5a2f157edf/image.png)
![image](uploads/c6bfb4d1b92cc64ede0e16471f4dd825/image.png)

- and see project overview again

![image](uploads/52be9dc12148aa4cac3136459a218e1d/image.png)

- it changes and sets the new one as it primary model. Also you may have noticed that epochs went down to 0 as it doesn't have any data about the new model
- if we look it more closely at /models/model_id

![image](uploads/d072a0b08041503bbab200c6139329fc/image.png)

- there isn't any data about it and this is normal as it was just uploaded

</details>
