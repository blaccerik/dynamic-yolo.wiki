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

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/aadec05f-0fcd-406f-9242-bd1c1df55b47)
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/fe7302f8-1283-4bad-9c0c-08e00bdc6a53)


- to get more detailed view go to http://localhost:5000/swagger/#/Results%20Requests/get_results__result_id_
- and enter result id

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/07c75bcb-bffd-442d-acea-2ba60da5c3b5)



- here we can see all metric, losses and ap (average precision) per class
- since this results was generated using val dataset we also see epoch nr

</details>

## 11. Images.   
<details><summary>Click to expand</summary>  

- to view data about projects images go to http://localhost:5000/swagger/#/Project%20Requests/get_projects__project_id__images

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/886266f9-8ade-40ea-97c2-4296e95e59b8)
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/b20c1c09-55ff-45f0-90a1-fbbeaab18a9e)


- there you can see a list of images and data about them, like which models they have helped train, which annotations are related to them and which subset they belong in
- to view to image you can go to http://localhost:5000/swagger/#/Images%20Requests/get_images__image_id_

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/66565dea-6021-4a35-b11a-04e496a558a4)

- lets enter a image id

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/f927ad39-98a5-41b1-af47-642347caec53)

- normal image

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/fb4e139c-dbcb-4d04-96af-8ceac5811db0)

- there are different query parameters
- "error_id" - only show certain error 
- "show_annotation" - show human made annotations
- "model_id" - show all annotations made by a certain model. You can also enter "latests" to use latest model in that project or "all" to show all model annotations at once. 
- lets set "show_annotation" to true

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/61207419-d5c9-4c81-a5af-974f0675e2be)
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/edf81f38-fe90-417b-8d14-ef464a36a3ad)

- each bounding box has class id (first number) and annotation id (second number)
- if we wish to see names of objects we need to upload classes to project
- this can be done at http://localhost:8080/swagger/#/Project%20Requests/post_projects__project_id__upload_classes

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/a5077db9-a31c-426d-9064-b9c39c1f423d)

- we need to upload a txt file with all the classes explained like so

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/39404f61-6d74-45fc-8d98-14bb8729916a)

- once we have uploaded it lets see the same image again with "show_annotation" true

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/b2c8a0d0-8543-4a90-a4e8-347c5fc02bc4)

- now there are names for class ids. Now its more human readable
- if this image's project has "always_check" setting set to true and we have a trained it with it or we have manually added project to queue with task "check" then there is data about its errors in the database. 
- If we set "model_id" to "all" we can see them all

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/fc9a666d-5367-4630-b7c4-cff1569127ed)
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/c1f0ee43-be11-469e-b773-5c945f6b1984)

- as you can see there is a lot of data so lets same thing but use "latest"

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/4ca9f604-6cea-45ca-a288-8b09edc7ed95)
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/8b306c53-8e2a-49c4-8d9f-fb6f297f2251)

- all the green boxes are human made annotation that the model managed to find succesfully
- all the yellow ones are which model didn't find or had a mismatch (size / class was too different)
- all the red ones are boxes model found but human didn't. It can can mean that there is a annotation there which humans missed or there is a human made annotation there but model's one was too different. Red boxes also a have a third number which shows the confidence of the annotation
- if we only want to see error we can turn "show_annotation" off or if we only want to see specific error we can set "error_id" to it
- to get this info in json go to http://localhost:5000/swagger/#/Images%20Requests/get_images__image_id__errors
- and enter image id

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/72434752-fade-4e6d-8dfb-75e66f8431bf)
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/a54e568c-dce1-4178-9d0c-9f6a261de258)
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/659290d6-5218-4198-9a3c-668e585281bd)

"missing_human_annotations" - shows all model made annotations that didnt match to any human made ones
"missing_model_annotations" - shows all human made annotations that human didnt see
"human_made_annotations" - shows all human made annotations
"mismatch" - shows 1 model and 1 human annotations that were close enough but there was a mismatch in position, size or class id

</details>

## 12. Annotations.   
<details><summary>Click to expand</summary>  

- to view projects annotations you can go to http://localhost:5000/swagger/#/Project%20Requests/get_projects__project_id__annotations

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/217e78ef-c44a-4593-9f6c-7e8f4145656d)
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/f236a000-8434-4096-8f67-67a9175c0e7a)


- here you get general info about annotations
- to see more go to http://localhost:5000/swagger/#/Annotations%20Requests/get_annotations__annotation_id_

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/ddba443f-60f0-4dec-bbe6-1175aaf8a3ec)
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/c659481a-b3c9-4e99-a358-f2a3fb2ba399)

- if we wish to edit a annotation we can do that here http://localhost:8080/swagger/#/Annotations%20Requests/put_annotations__annotation_id_

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/61efec62-176b-4270-b743-c0466f058ad7)
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/3f7da755-46a8-441b-a8dc-a467d4574328)


- lets see if it worked

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/64c8c61a-e6bc-4720-bbd1-079e72bf7294)


- if we want to remove an annotation we can to that here http://localhost:8080/swagger/#/Annotations%20Requests/delete_annotations__annotation_id_

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/c868482e-cb28-4f49-b69f-7c4f7aea74e4)
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/06a3a84d-d884-45e7-897c-4c41f74f4b2d)

- and if we search it

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/adc4650f-7bde-4d14-b380-6a51ccac6002)

- we can also manually add annotations here http://localhost:8080/swagger/#/Annotations%20Requests/post_annotations

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/b51553e8-f9d5-4c52-8673-1a83ace5bca0)
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/1e53db33-d136-4eec-bbed-fff9c23f61b1)

- and if we search it

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/ae4a51e5-bee3-41dc-bc79-93b05f506e92)

</details>

## 13. Errors (not project state).
<details><summary>Click to expand</summary>  

- If project has been "checked" meaning it has "always_check" true or user has manually added it to queue with task "check" then it generated data about the errors
-  we can see that data at http://localhost:8080/swagger/#/Project%20Requests/get_projects__project_id__errors

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/660c7b9b-03e4-44d3-8248-990a3e825c75)
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/be5ed68c-ba6b-43a1-8c20-7b7a9523693d)

- here we see a list of potential errors
- they are sorted using the weights in the project settings. Currently we used the default ones. The ones at the top are most likely to be errors
- we can see them closely at http://localhost:8080/swagger/#/Images%20Requests/get_images__image_id_

- lets enter image_id and error_id

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/6a1973e0-6133-48d2-96bb-8172d6ab6428)
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/e39c9ff1-3458-4763-8e65-1df5f034ef15)

- yellow one is human made and as we can see its wrong
- we can use the /annotations get, put, delete, post to write changes or we can use http://localhost:8080/swagger/#/Annotations%20Requests/post_annotations__annotation_error_id_

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/ff712b34-0e4d-46ee-92ae-5c6f9f257bab)

- here we only need to enter error id (38256), and "keep" value. "keep" has 4 different values
- "model" - you wish to keep the model made annotation and if there is a human one then delete it
- "human" - you wish to keep human annotation and if there is remove model made one
- "both" - you wish to keep both human and model ones
- "none" - both human and model ones are wrong
- since we saw that model was correct we need to keep model one
- but first lets see the image with only human annotations

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/eaa220a4-2cb8-4c47-af3e-1f5d8a0c8dc6)

- there we can see that the gray car hasn't been annotated

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/d4799255-eec4-4ca7-8957-d832d29ba293)
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/e51b5fe9-a3ca-4374-9740-3c8922a9b47c)

- now lets see image again

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/69df1be0-1f01-4ac3-8843-9533116f09a8)

- as you can see changes were written

</details>


## 14. Uploading a model.
<details><summary>Click to expand</summary>  

- If there is a need to upload a trained model into the system then it can be done at http://localhost:8080/swagger/#/Models%20Requests/post_models__project_id_

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/408a4117-00eb-41e8-ba55-563f9d2dc889)

- only pytorch models can be uploaded. 
- before we upload lets see project overview

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/825c755c-4182-4875-83b8-70fca30d3afb)

- there you can see latest model is 5
- now if we upload a new model

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/596704df-52ab-4fe8-b725-d0d709b6cc53)
![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/6e516c39-084e-4200-babb-f2fa697d01ab)

- and see project overview again

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/cbad111b-eae7-40b5-9cd1-8ed79c6c6da8)

- it changes and sets the new one as it primary model. Also you may have noticed that epochs went down to 0 as it doesn't have any data about the new model
- if we look it more closely at /models/model_id

![image](https://github.com/blaccerik/dynamic-yolo/assets/73612140/5c85e4ec-1bc4-4f87-9ade-f14ca76725ca)

- there isn't any data about it and this is normal as it was just uploaded

</details>
