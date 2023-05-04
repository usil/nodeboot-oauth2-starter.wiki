
## Flow Chart

<!-- 
@startuml

skin rose

title nodeboot-oauth2-starter


start

:Audit Database; 

if(Does the database have all the OAUTH2 tables and does each table contain the necessary columns?) then (yes)
  :Audit if the OAUTH2_Users table has an admin user;
    if(Has an admin user?) then (yes)
      'label';
    else(no)
      :Insert the data as roles, user, etc.;
    endif
else (no)

  :Create the OAUTH2 tables in the database and insert the data as roles, user, etc.;
endif

stop

@enduml

-->

![image](https://user-images.githubusercontent.com/66818290/236334999-f2164885-68c6-4e8a-b179-d80f6971259a.png)

PlantText: [Edit](https://www.planttext.com/?text=ZL4xRy8m4DxlLzn6a8214OQ2oa0dbZ9Nb_YYM7NiodT1uj_tdAIeGXtgoVvUz_11bB8EVG2GJnyn9s40zHeOOt9SfwJhH8Dss_KevGmcBJU0tN5mNl54IZK9xn70jzKfiQ1sZ6x6iQCR8uKmefVZzVsyHQE2wIWwTCN0r7GJY4sAIjPBKKTkM8JotT0mz55UbWMFMDrPbe0uz-3RN-4VL-4iSrf7fGgIworoC69lBZH3TNvcdhFBMGIgEImc4mVXAgOVRlSMpQMFOT42SxAnLcFS2bcRpUoCphTG_3W6bCvVCvFo7qkPPt_ihop9_wlKLCR-9tq17Emr_kmt)

## Authors

<table>
  <tbody>
    <td>
      <img src="https://avatars.githubusercontent.com/u/66818290?s=400&u=d2f95a7497efd7fa830cf96fc2dc01120f27f3c5&v=4" width="100px;"/>
      <br />
      <label><a href="https://github.com/iSkyNavy">Diego Ramos</a></label>
      <br />
    </td>
  </tbody>
</table>