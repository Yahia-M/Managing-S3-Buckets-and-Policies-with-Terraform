# Managing-S3-Buckets-and-Policies-with-Terraform

## **Log into Your Virtual Machine and Create a User**

1. **Create a New User**

   * Click on **Users** in the left sidebar, then click the **Create user** button.  
   * Enter `terraform-user` as the **User name** and click **Next**.  
2. **Assign Permissions**

   * On the **Set permissions** page, select **Attach policies directly**.  
   * Search for and select the **AdministratorAccess** policy to provide full permissions and click **Next**.  
3. **Complete User Creation**

   * Click **Create user**.  
4. **Create and Download Access Keys**

   * After the user is created, click on the user, then navigate to the **Security credentials** tab.  
   * Click **Create access key**, then **Command Line Interface (CLI)**. Click the **Confirmation** checkbox, and **Next**.  
   * Click **Create access key**. Click the **Copy** icon for **Access key** and **Secret access key** and save it in a secure place for later use.  
   * Click the **Done** button.  
   * If the **Continue without viewing or downloading** screen pops up, click the **Continue** button.

## **Clone Your Repository**
 
1. **Clone the Repository**

Use the following command to clone the required repository:  
 `git clone https://github.com/Yahia-M/LAB-Managing-S3-Buckets-and-Policies-with-Terraform.git`

*   
2. **Change into the Cloned Directory**

Navigate into the cloned repository:  
 `cd LAB-Managing-S3-Buckets-and-Policies-with-Terraform`

*   
3. **Ensure a Unique S3 Name**

Run the following, which will change the terraform so a unique bucket name will be created:  
 `sed \-i 's/bucket \= "globo-ps-bucket"/bucket\_prefix \= "globo-ps-bucket"/' main.tf`

* 

## **Configure AWS**

1. **Set Up AWS Credentials**

Configure the AWS CLI with the credentials from the AWS user you created earlier:  
 aws configure

*   
  * Input the **Access Key ID** and **Secret Access Key** you saved earlier. Enter `us-east-1` as the region, and press `Enter` to leave the output format field set to the default.

## **Initialize, Plan, and Apply the Terraform Code**

1. **Initialize Terraform**

In the directory containing your `main.tf` file, run the following command to initialize Terraform:  
 terraform init

*   
  * This command will download the necessary provider plugins and set up the backend for your Terraform project.  
2. **Run Terraform Plan**

Use the following command to see a preview of the changes that Terraform will make to your infrastructure:  
 `terraform plan`

*   
  * This command will show you which resources will be created, updated, or deleted without making any actual changes, and will take quite a few minutes.  
3. **Apply Terraform Configuration**

To apply the changes and create the resources defined in your `main.tf` file, run the following command:  
 `terraform apply \--auto-approve`

*   
  * This command will also take quite a few minutes.

## **Verify Resource Creation and Upload an Object**

1. **Head Back to the AWS Console**

2. **Open the S3 Service**

   * In the AWS Console, search for `S3` in the search bar and select the **S3** service.  
3. **Locate the S3 Bucket**

   * Find the S3 bucket that was created using your Terraform configuration.  
   * Its name will have the prefix **globo-ps-bucket**.  
   * Click on the bucket name to open it.  
4. **Upload a File**

   * Click the **Upload** button.  
   * Click **Add files** and select a file from your local computer to upload.  
   * Once the file is selected, click **Upload** at the bottom of the page to start the upload process.  
5. **Get the Object URL**

   * Click the name of your object.  
   * Go to the **Properties** tab of the uploaded object.  
   * Copy the **Object URL**.  
6. **Test Public Access**

   * Open a new browser tab and paste the **Object URL**.  
   * Verify that the object is accessible without requiring any credentials.

