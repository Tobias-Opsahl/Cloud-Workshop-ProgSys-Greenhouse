# Prog.Sys() Cloud Workshop

Welcome to the cloud workshop for Prog.Sys() with DNB Greenhouse April 15 2026. You now have the opportunity to play around in an AWS sandbox environment and make what you want to. Below is an introduction on how to log in and a small task with S3 and Lambda to get started.

## Log in

Go to `https://<ACCOUNT_NUMER>.signin.aws.amazon.com/console` to login, where `<ACCOUNT_NUMER>` will be given to you by the instructors. Here you can log in with a username and password, also given to you by one of the instructors.

![AWS login page](images/aws-login.png)

You should be able to log into the AWS Greenhouse Sandbox environment with a restricted user. This user has a small subset of privileges in the account, enough to do the tasks below. However, you are more than welcome to try other AWS services if you want to. Please ask one of the instructors and we will attach the policies on demand.

Even though you have different users, all of them belong to the same AWS account. This means you will be able to interfere with services created by other users and Greenhousers. This is a sandbox, so there is not much damage to be done even if you delete unknown services, but of course try to not edit or delete any services that you did not create. This will be made easier by the naming convention outlined below.

You can change to dark mode by pressing the cog wheel icon in the top bar. Since only has the subset of permissions needed for these tasks, the start page will contain some dashboards that will say that you do now have sufficient access to view. If there are any other services you want to try out, please ask the instructors.

## The task

We will make a simple Lambda function that will be triggered when a file is uploaded in S3. It will then read this file, process it, and write the processed file back to S3. You can then monitor the behaviour in CloudWatch. This will give you experience with both a storage service (S3), compute (Lambda), monitoring (CloudWatch) and automisation (the trigger) with minimal setup, skipping networking, gateways and security setup which is needed to get started with a lot of other tasks (like websites). You are encouraged to build upon the task in any way you like, adding other services if you want to.

Start by selecting `Stockholm eu-north-1` at the dropdown at the top right. Remember that different regions are different data centers. If something exists in one region it exists only in that region, and it is not possible to easily move it. Before creating the services in the tasks below, double check that you have selected the correct region. If you create a service in another region, the easiest fix is to delete it, change to the correct region and create it again.

![The AWS console](images/aws-console.png)

## Naming convention

**Naming:** Since we have many users on the same account, it is important to follow a systematic naming schema. For any names you will create in this workshop, please start with the prefix `ps-user-XX` where `XX` is the user number you got to log in, for instance `ps-user-3` (here `ps` is shorthand for `Prog.Sys()`). This way it is much easier to distinguish who made what, which also simplifies cleaning up and deleting the services later. Other than that you can name the services you create anything you want, but try to make meaningful names, just as with variable and function names in programming.

As this account is not only for this workshop, but a general Greenhouse sandbox account, there is already a naming convention for it. It starts with `g`, followed by the two last digits of the year one started in Greenhouse, followed by a dash and the person's initials. For instance, I start with `g24tao`, which is why the users you logged in with started with that prefix.

Remember to please **delete the services you created before leaving**.

## S3

Let us start by making a bucket in S3. First, navigate to S3 by searching for `S3` in the menu in the web console on the top left. Before you click on the service in the results, you can give the service a star to get easy access in the bookmarks later. You can now click the `create bucket` button at the top right.

![Searching for S3](images/s3-search.png)

After pressing `create bucket` you will be sent to a page to enter settings for the bucket. **Remember that there will be an overwhelming amount of possible adjustment, but you will almost only need a small subset of it**. We will create two buckets, one for input data and one for output data. Simply add a name with your prefix, scroll all the way down and press the orange `Create Bucket` button at the bottom right. You can also enter a tag with the key-value pair `owner: ps-user-XX`, which is another way to categorize services. You can for instance name your two buckets `ps-user-XX-input-bucket` and `ps-user-XX-output-bucket`, but as long as you follow the naming convention you are free to choose yourself.

After the buckets are created, we can try uploading something. There are already a lot of existing buckets, so search for your prefix in the search bar (with the `Find buckets by name` text). Open it, press `Upload` at the top right, and upload a small file. Try to download it to see if it works.

![S3 bucket overview](images/s3-overview.png)

You are welcome to click around a bit in S3 before you move on to explore other possibilities and create whatever you feel like.

## Lambda

(Check that you still are in the correct region (`Stockholm eu-north-1`) before proceeding)

Now go search for `Lambda` in the search bar at the top left (and give it a star to bookmark it). Click on `Create Function` at the top right. Make sure the `Author from scratch` button at the top left is selected (it should be by default). Then, enter a name (following the naming convention) and select `Python 3.14` in the dropdown in the `Runtime` field below the name. At the bottom of this block, expand the `Change default execution role`. Choose `Use another role` and search for and select `g24tao-ps-default-lambda-role`. Scroll all the way down to the bottom and click `Create function`.

To summarize, when creating the Lambda function, input the name, select the Python 3.14 runtime, choose the `g24tao-ps-default-lambda-role`, and keep everything else as the default.

**Execution role:** Following security best practice, every service in AWS has no privileges unless specifically added. The default role only has access to the CloudWatch logs, but our Lambda also needs to read and write to S3. The `g24tao-ps-default-lambda-role` also has a policy for this. A "policy" is a specific rule for what a thing is allowed to do. A "role" is a set of policies that a server can activate when running. The user you logged in with has attached a group with several policies, full access to S3, Lambda and CloudWatch, and the ability to attach a role to a Lambda function. If these were not specifically attached, you would not have been authorized to perform these actions.

![Lambda function overvieweditor](images/lambda-overview.png)

After creating the function, you will be sent to another UI with a lot of stuff to do. Most importantly, you can edit the Lambda function in the browser, or open it in Visual Studio Code. For the purposes of this workshop, the easiest approach is probably to edit directly in the UI, or writing in a text editor of your choice and copy pasting over to the web UI.

We want to make a Lambda that reads a file from the input bucket in S3, processes it in some way, then writes it back to the output bucket. Let us start by adding the trigger, which tells the Lambda when to run. Click `+ Add trigger` at the bottom left of the top left box (`Function overview`). Search for and select `S3` in the dropdown menu for `source`. Search for your input bucket under `Bucket` and select it. Read and acknowledge the recursive message warning and click `Add` at the bottom right. We will avoid recursive calls by using different buckets for reading and writing, but it is ok if you invoke such a recursive function call by accident.

To save you from spending too much time on how to read and write to a bucket, you can use the code snippet below. The code has some comments in case you want to understand the logic. Please fill in the name of your output bucket and write the logic for the text processing. You can for instance start with just converting a text file to lower case (`.lower()`). You can write more interesting logic if you want to, such as performing a [Caeser Chipher](https://en.wikipedia.org/wiki/Caesar_cipher), performing calculations or editing an image, anything you want to. It may be wise to do something very simple first and get that working before you move on to something else.

The print statements will be redirected to CloudWatch logs. You can edit these and add more in any way you like. This can help both with monitoring and checking that the function works as expected and with trouble shooting if something does not work.

You can also add custom logic which processes only files with certain patterns in the filename, logs differently depending on filetype, more Lambda functions, Lambda functions that trigger other Lambda functions, or anything else you want.

```python
import boto3
import urllib.parse

# This creates a client, something to communicate with, to S3.
s3 = boto3.client("s3")
OUTPUT_BUCKET_NAME = "<your-input-bucket-name>"


def lambda_handler(event, context):
    """
    This Lambda will be triggered when a file is uploaded to our input
    bucket in S3. Then, AWS will send an event object with JSON data containing
    details of what happened. The JSON gets converted to a dictionary in
    Python. The `context` argument contains additional metadata we can ignore.
    """
    # Information in the event is the first (and only) element in "Records"
    record = event["Records"][0]
    input_bucket_name = record["s3"]["bucket"]["name"]
    # S3 URL-encodes the data, so we decode it back to plain text.
    # Here "key" is the name of the file.
    input_filename = urllib.parse.unquote_plus(record["s3"]["object"]["key"])

    # Log something to CloudWatch
    print(f'Recieved file "{input_filename}" in bucket "{input_bucket_name}"')

    # Use the bucket name and filename to get the file from S3.
    response = s3.get_object(Bucket=input_bucket_name, Key=input_filename)
    # Read the file and decode to text.
    content = response["Body"].read().decode("utf-8")

    print(f"Original content of file: {content}")

    # TODO: Enter the processing logic of the file here.
    # Now `content` is a variable of type string that you can edit in any
    # way you like. You can start simple by just converting to lowercase.
    results = content
    results = results.encode("utf-8")  # Convert back to UTF-8

    # Create the output filename. This can be based on the input filename.
    output_filename = "<YOUR_OUTPUT_FILENAME>"  # You can use `input_filename`
    s3.put_object(Bucket=OUTPUT_BUCKET_NAME, Key=output_filename, Body=results)

    # Write a suitable log to CloudWatch here
    print("")

    return {"statusCode": 200, "body": f"Processed {input_filename}"}
```

When you are done editing, remember to press the `Deploy` button at the left. This will actually upload and deploy the code you wrote to the Lambda.

## Testing the setup and reviewing logs in CloudWatch

In principle the setup should now work, but there will most likely be some issues before it works properly. Attempt to trigger the function by uploading a small file to your input bucket. Refresh and see if anything gets uploaded in the output bucket. If it does, try to download and inspect the content. If it works already, congratulations, if not, we will debug it shortly. Feel free to always ask the instructors for advice.

Let us look at the CloudWatch logs, both if the function worked as expected or not. Search for `CloudWatch` at the top left search bar, star it and select it. In the left menu, select `Logs` and `Log Management`. If the Lambda runs (successfully or not), the Lambda should have created a log group named `/aws/lambda/<name-of-your-lambda-function>`. Try to search for it. If you can not find it, the Lambda was probably not called. Check if you added the trigger correctly and feel free to ask the instructors for help.

![CloudWatch log events](images/cloudwatch.png)

If you find the log group, click it. The logs will appear under `Log streams`. Each time the Lambda is called a new stream will be added. If you can see a stream, please select it and view the logs. This should contain all the print-statements that run and additional information from AWS. If the function was called, but did not produce an output file as expected, try to debug it by reading the log. If the function resulted in an error you should be able to read it here. Feel free to add more print statements in the Lambda, call it again and view the new logs for more information.

Check that you still are in the correct region (`Stockholm eu-north-1`) and that all the resources you created are in that region. If you can not find one of the services you created, it may have been created in another region.

## Concluding remarks

Congratulations for making it this far, or however long you managed to get. Hopefully the task above worked as a gentle introduction to cloud without too much setup. You are encouraged to try around more on your own if you like to. You can add more logic to the setup or try some other services in AWS. Ask the instructors to add about services to try and they can add suitable privileges to your user.

Remember to delete all the services you created before leaving, especially if you used other services than S3 and Lambda. In S3 you can select the bucket with the checkmark at the left and press `Delete`. In Lambda, select the checkmark, select the `Actions` dropdown at the top right and press `Delete`.

![no gif :(](https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExOTlzdWh6eHR5YWxtajI2dTdxZTFkdWphNGEzanVnNzEydGNvdGozZyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/JIX9t2j0ZTN9S/giphy.gif)
