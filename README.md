# Assessment Technical Task


Assesment Technical Test **balance sync logs** to detect overdrafts and anomalies.  

It runs in a **Docker container** so you can execute it on **Windows**, **Mac**, or **Linux** without installing Python or dependencies.


## Requirements

- **Docker** installed and running on your machine.
- Place your input log files in the `balance-sync-logs/` folder before running the container.

## Getting Started

### Setup
1. Create a folder to hold the needed and required files. For example, name it `Calo_Test`:
   ``` mkdir Calo_Test ```
   
2 : Change directory into the folder:
``` cd Calo_Test ```

3 : Extract the attached ZIP file (Calo_Test_Implementation.zip) into the folder.

4 : Change directory into the extracted Calo_Test folder:

``` cd Calo_Test_Implementation ```

5 : Ensure the Dockerfile exists into this folder:

## Building and Running

Build and Start the Docker Image: Run the following command to build:

```docker build . -t build_image_calo```

The Dockerfile includes necessary instructions, such as installing libraries and placing required files into the containers.

### Running through below command 
#####On Windows ( CMD ): 

```docker run --rm -v "%cd%\balance-sync-logs:/app/balance-sync-logs" -v "%cd%\output:/app/output" build_image_calo```

#####On Windows ( PowerShell ): 

```docker run --rm -v "${PWD}\balance-sync-logs:/app/balance-sync-logs" -v "${PWD}\output:/app/output" build_image_calo```

#####On MAC / Linux (Shell): 

```
docker run --rm \
  -v "$(pwd)/balance-sync-logs:/app/balance-sync-logs" \
  -v "$(pwd)/output:/app/output" \
  build_image_calo
```

##Output Files

After execution, the results will be saved in the output/ folder on your local machine.


## Anomaly Detection Rules

The code identifies a record as **anomalous** if it matches **any** of the following:

1. **Negative Balance Overdraft**
   - `paymentBalance` < 0 **and** `paymentBalance == newBalance`
   - `error_message` starts with:
     ```
     Subscriber will have a negative balance due to this action
     ```

2. **Not Sync Data**
   - `paymentBalance` is **not empty** and **not equal** to `newBalance`
   - `error_message` contains:
     ```
     subscription balance and paymentBalance are not in sync
     ```

3. **Missing Payment Balance/Other Error Flags**
   - `paymentBalance` is empty
   - `newBalance` is correct (positive or expected value)
   - No error message present

&&&   **Correct Records**:  &&& 
`paymentBalance` and `newBalance` have the same positive value and no error message.

## Additional Notes

Documentation for code logic and implementation details can be found in the respective Python files.

