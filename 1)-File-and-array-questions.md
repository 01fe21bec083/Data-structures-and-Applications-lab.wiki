1) taking input from the file and sorting it and store it in another file.

#include <stdio.h>

#include <stdlib.h>

void print(int a[5])

{

  for(int i=0;i<5;i++)

   {
    printf("%d ",a[i]);/*print the array elements*/
   }

}

int main()

{

   FILE *fp,*fp1;

   int temp;

   fp=fopen("file1.txt","w");/*open the new file1 in write mode*/

   int a[5],b[5];

   int i=0;

   printf("enter the array element");

   for(i=0;i<5;i++)

   {
    scanf("%d",&a[i]);/*taking the array elements from the user*/
   }

   print(a);/*calling the function print*/

   for(int i=0;i<5;i++)

   {
   fprintf(fp,"%d ",a[i]);/*writing the array elements int the file 1*/
   }

   fclose(fp);/*closing the existing file*/

  fp=fopen("file1.txt","r");/*open the file 1 in read mode*/

  for(i=0;i<5;i++)

    {
     fscanf(fp,"%d",&b[i]);/*reading the elements from the file 1 and taking them in new array b*/
     }

  fp1=fopen("file2.txt","w");/*open the new file2 in write mode*/

/*sorting the array elements */

  for(i=0;i<5;i++)

  {

      for(int j=i+1;j<5;j++)

    {
          if(b[j]<b[i])
          {
          temp=b[j];/*swap the elements*/

          b[j]=b[i];

          b[i]=temp;

          }

      }

  }

  print(b);/*calling the function print*/

   for(int i=0;i<5;i++)

   {
   fprintf(fp1,"%d ",b[i]);/*writing the array elements int the file 2*/
   }

   fclose(fp);/*closing the existing file 1*/

  fclose(fp1);/*closing the existing file 2*/

}


2) taking random numbers and store it into another file

 
#include <stdio.h>

#include <stdlib.h>

void sort(int a[],int n,FILE *fp)

/*sorting the array elements*/

{

    for(int i=0;i<n-1;i++)/*run the loop upto n-1*/

    {

        for(int j=0;j< n-i-1;j++)

        {
            if(a[j]>a[j+1])

            {
                int temp=0;

                temp=a[j];/*swap the elements*/

                a[j]=a[j+1];

                a[j+1]=temp;

            }

        }

    }

    for(int i=0;i<n;i++)

    {

        fprintf(fp,"%d ",a[i]);/*writing the array elements int the file 2*/

    }

}

int main()

{

    int n;

    FILE *fp;

    fp=fopen("test.txt","w");

    if(fp==NULL)

    {
        printf("\nFile not created.");
        exit(0);
    }

    printf("\nEnter number of elements:  ");

    scanf("%d",&n);

    int a[n];

    for(int i=0;i<n;i++)

    {
        a[i]=rand()%100;
    }

    for(int i=0;i<n;i++)

    {
        fprintf(fp,"%d ",a[i]);
    }

    fclose(fp);

    fp=fopen("test1.txt","w");

    if(fp==NULL)

    {
        printf("\nFile not opened.");
        exit(0);
    }

    sort(a,n,fp);

    fclose(fp);
    return 0;

}

3) calculating time taken by bubble sort technique by time function

#include <stdio.h>

#include <stdlib.h>

#include <time.h>

void sort(int b[],int m)

{

    for(int i=0;i<m-1;i++)

    {

        for(int j=0;j<m-i-1;j++)

        {
            if(b[j]>b[j+1])
            {
                int temp=0;

                temp=b[j];

                b[j]=b[j+1];

                b[j+1]=temp;

            }

        }

    }

}

int main()

{

    int n,m;

    time_t t1,t2,t;

    FILE *fp;

    printf("\nEnter number of random elements:  ");

    scanf("%d",&n);

    int a[n];

    for(int i=0;i<n;i++)

    {
        a[i]=rand()%100;
    }

    fp=fopen("test2.txt","w");

    if(fp==NULL)

    {
        printf("\nFile not created");
        exit(0);
    }

    for(int i=0;i<n;i++)

    {
        fprintf(fp,"%d ",a[i]);
    }

    fclose(fp);

    fp=fopen("test2.txt","r");

    printf("\nEnter number to be sorted:  ");

    scanf("%d",&m);

    int b[m];
    
    if(fp==NULL)

    {
        printf("\nFile not opened");
        exit(0);
    }

    for(int i=0;i<m;i++)

    {
        fscanf(fp,"%d",&b[i]);
    }

    fclose(fp);

    t1=time(NULL);

    sort(b,m);

    t2=time(NULL);

    t=t2-t1;

    printf("\nTime taken: %d",t);

    return 0;

}