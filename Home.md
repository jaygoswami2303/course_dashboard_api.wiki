# API Endpoints #

## Course API ##
----

### Certificate Count ###
  Fetching courses with their count of certificates.

* **URL**

  /api/courses/v2/certificates/count/

  /api/courses/v2/certificates/count/{<course_organization>+<course_name>+<course_run>}/
  
* **Method:**
  
  `GET`
  
*  **URL Params**

   **Optional:**
 
   `{<course_organization>+<course_name>+<course_run>}`


* **Success Response:**
  
  * **Code:** 200 *SUCCESS*
  
    **Content:** 
    ```json
    {
        "course_id": "course-v1:IITB+CSE101+2017",
        "name": "CSE101",
        "run": "2017",
        "organization": "IITB",
        "certificate_count": 1
    }
    ```
    
* **Error Response:**

  * **Code:** 401 *UNAUTHORIZED*

    **Content:** 
    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 403 *FORBIDDEN*

    **Content:** 
    ```json
    { "detail": "You do not have permission to perform this action." }
    ```

  * **Code:** 403 *FORBIDDEN*

    **Content:** 
    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 404 *NOT FOUND* 

    **Content:** 
    ```json
    { "detail": "Not Found" }
    ```
    
* **Sample Call:**
  ```bash
  http GET <edx host>/api/courses/v2/certificates/count/IITB+CSE101+2017/ 'Authorization:Bearer <Access Token>'

  curl -H 'Accept:application/json; indent=4' <edx host>/api/courses/v2/certificates/count/IITB+CSE101+2017/ -u <username>:<password>
  curl -H 'Authorization: Bearer <Access Token>' <edx host>/api/courses/v2/certificates/count/IITB+CSE101+2017/
  ```

* **Notes:**

  Last Update - 04/07/2017


### Certificate Details ###
  Fetching courses with their students who are getting certificates.

* **URL**

  /api/courses/v2/certificates/detail/

  /api/courses/v2/certificates/detail/{<course_organization>}+{<course_name>}+{<course_run>}/
  
* **Method:**
  
  `GET`
  
*  **URL Params**

   **Optional:**
 
   `{<course_organization>}+{<course_name>}+{<course_run>}`


* **Success Response:**
  
  * **Code:** 200 *SUCCESS*
  
    **Content:** 
    ```json
    {
        "course_id": "course-v1:IITB+CSE101+2017",
        "name": "CSE101",
        "run": "2017",
        "organization": "IITB",
        "certificate_students": [
            {
                "id": 8,
                "username": "amol",
                "email": "amol@example.com",
                "grade_score": "1.00"
            }
        ]
    }
    ```
    
* **Error Response:**

  * **Code:** 401 *UNAUTHORIZED*

    **Content:** 
    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 403 *FORBIDDEN*

    **Content:** 
    ```json
    { "detail": "You do not have permission to perform this action." }
    ```

  * **Code:** 403 *FORBIDDEN*
    **Content:** 
    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 404 *NOT FOUND*
    **Content:** 
    ```json
    { "detail": "Not Found" }
    ```
    
* **Sample Call:**
  ```bash
  http GET <edx host>/api/courses/v2/certificates/detail/IITB+CSE101+2017/ 'Authorization:Bearer <Access Token>'

  curl -H 'Accept:application/json; indent=4' <edx host>/api/courses/v2/certificates/detail/IITB+CSE101+2017/ -u <username>:<password>
  curl -H 'Authorization: Bearer <Access Token>' <edx host>/api/courses/v2/certificates/detail/IITB+CSE101+2017/
  ```

* **Notes:**

  Last Update - 04/07/2017

    
### Course List ###
  Fetching list of courses.

* **URL**

  /api/courses/v2/courses/
 
* **Method:**
  
  `GET`
  
*  **URL Params**

   None

* **Success Response:**
  
  * **Code:** 200 *SUCCESS*
  
    **Content:** 
    ```json
    {
    "count": 9,
    "num_pages": 1,
    "current_page": 1,
    "results": [
        {
            "course_id": "IITB+CSE101+2017"
        },
        {
            "course_id": "IITBombay+CS007+2017_T1"
        },
        {
            "course_id": "IISC-Blr+ACC101+2017"
        },
        {
            "course_id": "alpha+CSPROB+library"
        },
        {
            "course_id": "IITBOMBAY+CS109+2017"
        },
        {
            "course_id": "IIMB+BS101+2017_BS1"
        },
        {
            "course_id": "IITB+CSE005+2017"
        },
        {
            "course_id": "IITBOMBAY+CS402+2016"
        },
        {
            "course_id": "IITBombayX+API101+2017_T1"
        }
    ],
    "next": null,
    "start": 0,
    "previous": null
    }
    ```
    
* **Error Response:**


  * **Code:** 401 *UNAUTHORIZED*

    **Content:** 
    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 403 *FORBIDDEN*
    **Content:** 
    ```json
    { "detail": "Authentication credentials were not provided." }
    ```
    
* **Sample Call:**
  ```bash
  http GET <edx host>/api/courses/v2/courses/ 'Authorization:Bearer <Access Token>'

  curl -H 'Accept:application/json; indent=4' <edx host>/api/courses/v2/courses/ -u <username>:<password>
  curl -H 'Authorization: Bearer <Access Token>' <edx host>/api/courses/v2/courses/
  ```
* **Notes:**

  Last Update - 04/07/2017

### Course Student List ###
  Fetching list of courses with all its students.

* **URL**

  /api/courses/v2/detail/

  /api/courses/v2/detail/{<course_organization>}+{<course_name>}+{<course_run>}/
 
* **Method:**
  
  `GET`
  
*  **URL Params**

   **Optional:**
 
   `{<course_organization>}+{<course_name>}+{<course_run>}`

* **Success Response:**
  
  * **Code:** 200 *SUCCESS*
  
    **Content:** 
    ```json
    {
            "course_name": "CSE101",
            "course_organization": "IITB",
            "course_run": "2017",
            "students": [
                {
                    "id": 6,
                    "name": "admin",
                    "email": "admin@example.com",
                    "total_score": "0.00",
                    "grade": "Fail",
                    "is_active": 1,
                    "last_login": "2017-07-04T17:34:23.718327"
                },
                {
                    "id": 8,
                    "name": "amol",
                    "email": "amol@example.com",
                    "total_score": "1.00",
                    "grade": "Pass",
                    "is_active": 1,
                    "last_login": "2017-07-04T16:25:56.203004"
                }
            ]
        }
    "next": null,
    "start": 0,
    "previous": null
    }
    ```
    
* **Error Response:**


  * **Code:** 401 *UNAUTHORIZED*

    **Content:** 
    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 403 *FORBIDDEN*

    **Content:** 
    ```json
    { "detail": "You do not have permission to perform this action." }
    ```

  * **Code:** 403 *FORBIDDEN*
    **Content:** 
    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 404 *NOT FOUND*
    **Content:** 
    ```json
    { "detail": "Not Found" }
    ```
    
* **Sample Call:**
  ```bash
  http GET <edx host>/api/courses/v2/detail/IITB+CSE101+2017/ 'Authorization:Bearer <Access Token>'

  curl -H 'Accept:application/json; indent=4' <edx host>/api/courses/v2/detail/IITB+CSE101+2017/ -u <username>:<password>
  curl -H 'Authorization: Bearer <Access Token>' <edx host>/api/courses/v2/detail/IITB+CSE101+2017/
  ```
* **Notes:**

  Last Update - 04/07/2017

### Course Structure ###
  Fetching courses with their structures.

* **URL**

  /api/courses/v2/structures/

  /api/courses/v2/structures/{<course_organization>}+{<course_name>}+{<course_run>}/
 
* **Method:**
  
  `GET`
  
*  **URL Params**

   **Optional:**
 
   `{<course_organization>}+{<course_name>}+{<course_run>}`

* **Success Response:**
  
  * **Code:** 200 *SUCCESS*
  
    **Content:** 
    ```json
    {
            "course_id": "IITB+CSE101+2017",
            "section": [
                {
                    "name": "Section",
                    "subsection": [
                        {
                            "name": "Subsection",
                            "unit": [
                                {
                                    "name": "Unit"
                                }
                            ]
                        }
                    ]
                }
            ]
        }
    ```
    
* **Error Response:**


  * **Code:** 401 *UNAUTHORIZED*

    **Content:** 
    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 403 *FORBIDDEN*
    **Content:** 
    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 404 *NOT FOUND*
    **Content:** 
    ```json
    { "detail": "Not Found" }
    ```
    
* **Sample Call:**
  ```bash
  http GET <edx host>/api/courses/v2/structures/IITB+CSE101+2017/ 'Authorization:Bearer <Access Token>'

  curl -H 'Accept:application/json; indent=4' <edx host>/api/courses/v2/structures/IITB+CSE101+2017/ -u <username>:<password>
  curl -H 'Authorization: Bearer <Access Token>' <edx host>/api/courses/v2/structures/IITB+CSE101+2017/
  ```
* **Notes:**

  Last Update - 04/07/2017

### Courses Discussions ###
  Fetching courses with their count of discussions and questions.

* **URL**

  /api/courses/v2/discussions/courses/

  /api/courses/v2/discussions/courses/{<course_organization>}+{<course_name>}+{<course_run>}/
 
* **Method:**
  
  `GET`
  
*  **URL Params**

   **Optional:**
 
   `{<course_organization>}+{<course_name>}+{<course_run>}`

* **Success Response:**
  
  * **Code:** 200 *SUCCESS*
  
    **Content:** 
    ```json
    {
            "course_id": "course-v1:abc+acb+2014",
            "count": {
                "discussion": 1
            }
        }
    ```
    
* **Error Response:**


  * **Code:** 401 *UNAUTHORIZED*

    **Content:** 
    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 403 *FORBIDDEN*

    **Content:** 
    ```json
    { "detail": "You do not have permission to perform this action." }
    ```

  * **Code:** 403 *FORBIDDEN*
    **Content:** 
    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 404 *NOT FOUND*
    **Content:** 
    ```json
    { "detail": "Not Found" }
    ```
    
* **Sample Call:**
  ```bash
  http GET <edx host>/api/courses/v2/discussions/courses/abc+acb+2014/ 'Authorization:Bearer <Access Token>'

  curl -H 'Accept:application/json; indent=4' <edx host>/api/courses/v2/discussions/courses/abc+acb+2014/ -u <username>:<password>
  curl -H 'Authorization: Bearer <Access Token>' <edx host>/api/courses/v2/discussions/courses/abc+acb+2014/
  ```
* **Notes:**

  Last Update - 04/07/2017

### Students Discussions ###
  Fetching students with their count of discussions and questions.

* **URL**

  /api/courses/v2/discussions/students/

  /api/courses/v2/discussions/students/{<student_id>}/
 
* **Method:**
  
  `GET`
  
*  **URL Params**

   **Optional:**
 
   `{<student_id>}`

* **Success Response:**
  
  * **Code:** 200 *SUCCESS*
  
    **Content:** 
    ```json
    {
            "user_id": 11,
            "count": {
                "discussion": 1
            }
        }
    ```
    
* **Error Response:**


  * **Code:** 401 *UNAUTHORIZED*

    **Content:** 
    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 403 *FORBIDDEN*

    **Content:** 
    ```json
    { "detail": "You do not have permission to perform this action." }
    ```

  * **Code:** 403 *FORBIDDEN*
    **Content:** 
    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 404 *NOT FOUND*
    **Content:** 
    ```json
    { "detail": "Not Found" }
    ```
    
* **Sample Call:**
  ```bash
  http GET <edx host>/api/courses/v2/discussions/students/11/ 'Authorization:Bearer <Access Token>'

  curl -H 'Accept:application/json; indent=4' <edx host>/api/courses/v2/discussions/students/11/ -u <username>:<password>
  curl -H 'Authorization: Bearer <Access Token>' <edx host>/api/courses/v2/discussions/students/11/
  ```
* **Notes:**

  Last Update - 04/07/2017

### Courses Grades ###
  Fetching courses with all its students and their grades.

* **URL**

  /api/courses/v2/grades/courses/

  /api/courses/v2/grades/courses/{<course_organization>}+{<course_name>}+{<course_run>}/
 
* **Method:**
  
  `GET`
  
*  **URL Params**

   **Optional:**
 
   `{<course_organization>}+{<course_name>}+{<course_run>}`

* **Success Response:**
  
  * **Code:** 200 *SUCCESS*
  
    **Content:** 
    ```json
     {
            "course_name": "CSE101",
            "course_organization": "IITB",
            "course_run": "2017",
            "students": [
                {
                    "id": 6,
                    "name": "admin",
                    "email": "admin@example.com",
                    "total_score": "0.00",
                    "units": {
                        "HW": "0"
                    },
                    "grade": "Fail"
                },
                {
                    "id": 8,
                    "name": "amol",
                    "email": "amol@example.com",
                    "total_score": "1.00",
                    "units": {
                        "HW": "1.0"
                    },
                    "grade": "Pass"
                }
            ]
        }
    ```
    
* **Error Response:**


  * **Code:** 401 *UNAUTHORIZED*

    **Content:** 
    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 403 *FORBIDDEN*

    **Content:** 
    ```json
    { "detail": "You do not have permission to perform this action." }
    ```

  * **Code:** 403 *FORBIDDEN*
    **Content:** 
    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 404 *NOT FOUND*
    **Content:** 
    ```json
    { "detail": "Not Found" }
    ```
    
* **Sample Call:**
  ```bash
  http GET <edx host>/api/courses/v2/grades/courses/IITB+CSE101+2017/ 'Authorization:Bearer <Access Token>'

  curl -H 'Accept:application/json; indent=4' <edx host>/api/courses/v2/grades/courses/IITB+CSE101+2017/ -u <username>:<password>
  curl -H 'Authorization: Bearer <Access Token>' <edx host>/api/courses/v2/grades/courses/IITB+CSE101+2017/
  ```
* **Notes:**

  Last Update - 04/07/2017

### Students Grades ###
  Fetching students with all their courses and the grades.

* **URL**

  /api/courses/v2/grades/students/

  /api/courses/v2/grades/students/{<student_id>}/
 
* **Method:**
  
  `GET`
  
*  **URL Params**

   **Optional:**
 
   `{<student_id>}`

* **Success Response:**
  
  * **Code:** 200 *SUCCESS*
  
    **Content:** 
    ```json
    {
            "id": 8,
            "name": "amol",
            "email": "amol@example.com",
            "courses": [
                {
                    "course_name": "CSE005",
                    "course_organization": "IITB",
                    "course_run": "2017",
                    "total_score": null,
                    "units": {},
                    "grade": ""
                },
                {
                    "course_name": "CSE101",
                    "course_organization": "IITB",
                    "course_run": "2017",
                    "total_score": "1.00",
                    "units": {
                        "HW": "1.0"
                    },
                    "grade": "Pass"
                },
                {
                    "course_name": "CS007",
                    "course_organization": "IITBombay",
                    "course_run": "2017_T1",
                    "total_score": null,
                    "units": {},
                    "grade": ""
                }
            ]
        }
    ```
    
* **Error Response:**


  * **Code:** 401 *UNAUTHORIZED*

    **Content:** 
    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 403 *FORBIDDEN*

    **Content:** 
    ```json
    { "detail": "You do not have permission to perform this action." }
    ```

  * **Code:** 403 *FORBIDDEN*
    **Content:** 
    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 404 *NOT FOUND*
    **Content:** 
    ```json
    { "detail": "Not Found" }
    ```
    
* **Sample Call:**
  ```bash
  http GET <edx host>/api/courses/v2/grades/students/8/ 'Authorization:Bearer <Access Token>'

  curl -H 'Accept:application/json; indent=4' <edx host>/api/courses/v2/grades/students/8/ -u <username>:<password>
  curl -H 'Authorization: Bearer <Access Token>' <edx host>/api/courses/v2/grades/students/8/
  ```
* **Notes:**

  Last Update - 04/07/2017

### Course Grading Policy ###
  Fetching courses with their grading policies.

* **URL**

  /api/courses/v2/grading_policies/

  /api/courses/v2/grading_policies/{<course_organization>}+{<course_name>}+{<course_run>}/
 
* **Method:**
  
  `GET`
  
*  **URL Params**

   **Optional:**
 
   `{<course_organization>}+{<course_name>}+{<course_run>}`

* **Success Response:**
  
  * **Code:** 200 *SUCCESS*
  
    **Content:** 
    ```json
    {
            "course_id": "IITB+CSE101+2017",
            "course_display_name": "Introduction to Programming",
            "organization": "IITB",
            "run": "2017",
            "name": "CSE101",
            "course_start": "2017-06-20",
            "course_end": "2017-06-21",
            "course_registration_start": "2017-06-20",
            "course_registration_end": "2017-06-21",
            "grader": [
                {
                    "min_count": 1,
                    "weight": 1.0,
                    "type": "Homework",
                    "drop_count": 0,
                    "short_label": "HW"
                }
            ],
            "grade_cutoffs": {
                "Pass": 0.5
            }
        }
    ```
    
* **Error Response:**


  * **Code:** 401 *UNAUTHORIZED*

    **Content:** 
    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 403 *FORBIDDEN*
    **Content:** 
    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 404 *NOT FOUND*
    **Content:** 
    ```json
    { "detail": "Not Found" }
    ```
    
* **Sample Call:**
  ```bash
  http GET <edx host>/api/courses/v2/grading_policies/IITB+CSE101+2017/ 'Authorization:Bearer <Access Token>'

  curl -H 'Accept:application/json; indent=4' <edx host>/api/courses/v2/grading_policies/IITB+CSE101+2017/ -u <username>:<password>
  curl -H 'Authorization: Bearer <Access Token>' <edx host>/api/courses/v2/grading_policies/IITB+CSE101+2017/
  ```
* **Notes:**

  Last Update - 04/07/2017

### Course Status ###
  Fetching Courses based on their Run status.
* **URL**

  /api/courses/v2/status/{`all`|`upcoming`|`ongoing`|`archived`}<_required_>
  /api/courses/v2/details/{`all`|`upcoming`|`ongoing`|`archived`}<_required_>

* **Method:**
  `GET`

*  **URL Params**

   **Required:**
   `all`|`upcoming`|`ongoing`|`archived`

* **Success Response:**

   * **Code:** 200 *SUCCESS*

     **Content:** 

    ```json
    [
        {
            "course_id": "course-v1:IITB+CSE101+2017",
            "course_display_name": "Introduction to Programming",
            "course_start": "2017-06-20T00:00:00",
            "course_end": "2017-06-21T12:00:00",
            "course_registration_start": "2017-06-20T00:00:00",
            "course_registration_end": "2017-06-21T12:00:00",
            "course_status": "archived",
            "course_team": {
                "course_instructors": [
                    {
                        "username": "admin",
                        "email": "admin@example.com"
                    }
                ],
                "course_members": [
                    {
                        "username": "admin",
                        "email": "admin@example.com"
                    }
                ]
            },
            "course_student_count": "2"
        },
        {
            "course_id": "course-v1:IITBombay+CS007+2017_T1",
            "course_display_name": "EPROCTORING COURSE",
            "course_start": "2017-01-01T00:00:00",
            "course_end": null,
            "course_registration_start": null,
            "course_registration_end": null,
            "course_status": "undefined",
            "course_team": {
                "course_instructors": [
                    {
                        "username": "admin",
                        "email": "admin@example.com"
                    },
                    {
                        "username": "Ayp1",
                        "email": "ayp1@example.com"
                    }
                ],
                "course_members": [
                    {
                        "username": "admin",
                        "email": "admin@example.com"
                    }
                ]
            },
            "course_student_count": "10"
        }
    ]
    ```

* **Error Response:**

  * **Code:** 403 *FORBIDDEN*

     **Content:** 
    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 404 *NOT FOUND*

    **Content:** 

    ```json
    { "detail": "Not Found" }
    ```

* **Sample Call:**

  ```bash
   curl -H 'Accept:application/json; indent=4' <edx host>/api/courses/v2/status/all -u <username>:<password>
  curl -H 'Authorization: Bearer <Access Token>' 10.129.103.53/api/courses/v2/status/details/all
  ```

* **Notes:**
  Last Update - 04/07/2017

### Course Faculty ###

  Fetching Courses based on their Faculty/Instructor.

* **URL**

  /api/courses/v2/faculties/summary/{<faculty_username>}<_optional_></br>
  /api/courses/v2/faculties/details/{<faculty_username>}<_optional_></br>

* **Method:**

  `GET`

*  **URL Params**

   **Optional:**

   `<faculty_username>`

* **Success Response:**

   * **Code:** 200 *SUCCESS*

     **Content:** 

    ```json
    {
    "faculty_id": 18,
    "faculty_email": "staff2@example.com",
    "faculty_username": "staff2",
    "faculty_course_list": [
        {
            "course_id": "course-v1:IITBombayX+API101+2017_T1",
            "course_display_name": "API Dashboards",
            "course_start": "2030-01-01T00:00:00",
            "course_end": null,
            "course_registration_start": null,
            "course_registration_end": null,
            "course_status": "undefined",
            "course_team": {
                "course_instructors": [
                    {
                        "username": "staff2",
                        "email": "staff2@example.com"
                    }
                ],
                "course_members": [
                    {
                        "username": "staff2",
                        "email": "staff2@example.com"
                    }
                ]
            },
            "course_student_count": "1"
        }
    ]
    }
    ```

* **Error Response:**
  * **Code:** 403 *FORBIDDEN*

    **Content:** 
    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 404 *NOT FOUND*

    **Content:** 
    ```json
    { "detail": "Not Found" }
    ```

* **Sample Call:**

  ```bash
  curl -H 'Accept:application/json; indent=4' <edx host>/api/courses/v2/faculties/summary/staff -u admin:admin123
  curl -H 'Authorization: Bearer <Access Token>' <edx host>/api/courses/v2/faculties/details/admin
  ```

* **Notes:**

  Last Update - 04/07/2017

### Course Cohorts ###

  Fetching Cohorts present in all courses OR individual courses

* **URL**

  /api/courses/v2/cohorts/{<course_id>}<_optional_>
    
* **Method:**

  `GET`

*  **URL Params**

   **Optional:**

   <course_id>

    Note:course_id is the string comprising <course_org>+<course_number>+<course_name>

* **Success Response:**

   * **Code:** 200 *SUCCESS*

     **Content:** 

    ```json
    [
        {
            "course_id": "course-v1:abc+acb+2014",
            "course_cohorts_list": [
                {
                    "cohort_id": 4,
                    "cohort_name": "abcd",
                    "cohort_student_list": [],
                    "cohort_type": "random"
                },
                {
                    "cohort_id": 2,
                    "cohort_name": "efgh",
                    "cohort_student_list": [],
                    "cohort_type": "manual"
                },
                {
                    "cohort_id": 1,
                    "cohort_name": "trial1",
                    "cohort_student_list": [
                        {
                            "username": "student1",
                            "id": 11
                        },
                        {
                            "username": "student3",
                            "id": 13
                        },
                        {
                            "username": "student55",
                            "id": 16
                        },
                        {
                            "username": "student2",
                            "id": 12
                        },
                        {
                            "username": "student4",
                            "id": 14
                        }
                    ],
                    "cohort_type": "manual"
                }
            ]
        }
    ]
    ```

* **Error Response:**

  * **Code:** 403 *FORBIDDEN*

     **Content:** 

    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 404 *NOT FOUND*

    **Content:** 
    ```json
    { "detail": "Not Found" }
    ```

* **Sample Call:**

  ```bash
   curl -H 'Accept:application/json; indent=4' <edx host>/api/courses/v2/cohorts/<course_id> -u <username>:<password>
  curl -H 'Authorization: Bearer <Access Token>' 10.129.103.53/api/courses/v2/cohorts/
  ```

* **Notes:**
  Last Update - 04/07/2017

### Course Roles ###
  Fetching Course Teams of  all the courses of the faculty whose credentials are provided.

* **URL**
  /api/courses/v2/roles/

* **Method:**
  `GET`|`POST`

*  **URL Params**

   None

* **Data Params**
    For post request following json is required-

    ```json
    {
    "course_org": "<course organization>",
    "course_number": "<course number>",
    "course_run": "<course run>",
    "role": "<course role>",
    "email_id": "<email>"
    }
    ```

* **Success Response:**

   * **Code:** 200 *SUCCESS*

     **Content:** 
     
    ```json
   [
        {
            "course_id": "course-v1:IITB+CSE005+2017",
            "course_instructors": [
                "admin@example.com"
            ],
            "course_members": [
                "admin@example.com"
            ]
        },
        {
            "course_id": "course-v1:IITB+CSE101+2017",
            "course_instructors": [
                "admin@example.com"
            ],
            "course_members": [
                "admin@example.com"
            ]
        },
        {
            "course_id": "course-v1:IITBombay+CS007+2017_T1",
            "course_instructors": [
                "admin@example.com",
                "ayp1@example.com"
            ],
            "course_members": [
                "admin@example.com"
            ]
        },
        {
            "course_id": "course-v1:IITBOMBAY+CS109+2017",
            "course_instructors": [
                "admin@example.com"
            ],
            "course_members": [
                "admin@example.com"
            ]
        },
        {
            "course_id": "course-v1:IITBOMBAY+CS402+2016",
            "course_instructors": [
                "admin@example.com"
            ],
            "course_members": [
                "admin@example.com"
            ]
        }
    ]
    ```

* **Error Response:**
 
 * **Code:** 403 *FORBIDDEN*

    **Content:** 

    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 401 *UNAUTHORIZED*

    **Content:** 

    ```json
    { "detail": "Authentication credentials were not provided." }
    ```

  * **Code:** 404 *NOT FOUND*

    **Content:** 

    ```json
    { "detail": "Not Found" }
    ```

* **Sample Call:**

  ```bash
  curl -H 'Accept:application/json; indent=4' <edx host>/api/courses/v2/faculties/staff -u admin:admin123
  curl -H 'Authorization: Bearer <Access Token>' <edx host>/api/courses/v2/faculties/admin
  ```

* **Notes:**
  Last Update - 04/07/2017
    