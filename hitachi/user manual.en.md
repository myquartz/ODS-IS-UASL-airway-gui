# Screen Operation Manual

---

## Screen List

* This section lists all the screens and provides descriptions for each.

| Screen                                                                     | Description                                                                                    | Notes                                                   |
| -------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| [Aircraft Information List Screen](#aircraftList)                          | Displays a list of registered aircraft information                                             |                                                         |
| [Aircraft Registration Screen](#aircraftReg)                               | Screen for registering unregistered aircraft                                                   |                                                         |
| [Aircraft Update/Delete Screen](#aircraftEdit)                             | Screen for updating or deleting registered aircraft information                                |                                                         |
| [Aircraft Reservation List Screen](#aircraftReserveList)                   | Displays a list of reserved aircraft                                                           |                                                         |
| [Aircraft Reservation Screen (Dialog)](#aircraftReserveReg)                | Screen for reserving aircraft                                                                  |                                                         |
| [Aircraft Reservation Update/Delete Screen (Dialog)](#aircraftReserveEdit) | Screen for updating or deleting aircraft reservation information                               | You cannot update or delete reservations made by others |
| [Droneport Information List Screen](#dronePortList)                        | Displays a list of registered droneport (takeoff/landing site) information                     |                                                         |
| [Droneport Registration Screen](#dronePortReg)                             | Screen for registering unregistered droneport information                                      |                                                         |
| [Droneport Update/Delete Screen](#dronePortEdit)                           | Screen for updating or deleting registered droneport information                               |                                                         |
| [Droneport Reservation List Screen](#dronePortReserveList)                 | Displays a list of reserved droneports                                                         |                                                         |
| [Droneport Reservation Update Screen](#dronePortReserveEdit)               | Screen for updating droneport reservation information                                          | You cannot update reservations made by others           |
| [Droneport Location & Detail Screen](#dronePortMap)                        | Displays the location of droneports on a map<br>Also shows detailed information about the site |                                                         |

---

<div style="page-break-before:always"></div>

<div id="aircraftList"/>

### Aircraft Information List Screen

* This screen is shown when the logged-in user is a route operator.

![](./image/機体情報一覧画面//機体情報一覧画面_航路運営者.png)

<br>

* This screen is shown when the logged-in user is a flight operator.

![](./image/機体情報一覧画面/機体情報一覧画面_運航事業者.png)

<br>

* This screen is shown when the logged-in user is a related party.

![](./image/機体情報一覧画面/機体情報一覧画面_関係者.png)

<br>

* Layout of the search options.

![](./image/機体情報一覧画面/機体情報一覧画面_検索オプション.png)

<br>

* Screen when the detail view is displayed.

![](./image/機体情報一覧画面/機体情報一覧画面_プレビュー表示.png)

<br>

#### List Display Items

* Data fields displayed in the list.

![](./image/機体情報一覧画面/機体情報一覧画面_一覧表示項目1.png)

<br>

![](./image/機体情報一覧画面/機体情報一覧画面_一覧表示項目2.png)

<br>

* Description of list display items ① through ⑬ on the Aircraft Information List Screen

| Item                      | Description                                                         | Notes                                                                                                                                   |
| ------------------------- | ------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| ① Aircraft ID             | Unique ID used to identify the aircraft                             |                                                                                                                                         |
| ② Aircraft Name           | Custom name given to the aircraft                                   |                                                                                                                                         |
| ③ Manufacturer            | The manufacturer of the aircraft                                    |                                                                                                                                         |
| ④ Serial Number           | Manufacturer-assigned number for the aircraft                       |                                                                                                                                         |
| ⑤ Aircraft Type           | Type of aircraft                                                    | \[Types]<br>1: Airplane<br>2: Rotorcraft (Helicopter)<br>3: Rotorcraft (Multirotor)<br>4: Rotorcraft (Other)<br>5: Glider<br>6: Airship |
| ⑥ Max Takeoff Weight (kg) | Maximum takeoff weight of the aircraft                              |                                                                                                                                         |
| ⑦ Weight (kg)             | Weight of the aircraft                                              |                                                                                                                                         |
| ⑧ Max Speed (km/h)        | Maximum speed of the aircraft                                       |                                                                                                                                         |
| ⑨ Max Flight Time (min)   | Maximum possible flight time of the aircraft                        |                                                                                                                                         |
| ⑩ Aircraft Certification  | Whether the aircraft is certified                                   |                                                                                                                                         |
| ⑪ DIPS Registration Code  | DIPS registration code                                              |                                                                                                                                         |
| ⑫ Aircraft Ownership Type | Type of ownership                                                   | \[Ownership Type]<br>1: Owned by operator<br>2: Rental aircraft                                                                         |
| ⑬ Owner ID                | ID used to identify the owning business, including rental companies |                                                                                                                                         |

<br>

#### Action Items

* These are items that trigger events when clicked.

![](./image/機体情報一覧画面/機体情報一覧画面_項目1.png)

<br>

![](./image/機体情報一覧画面/機体情報一覧画面_項目2.png)

<br>

* Descriptions of Action Items ① to ⑩ on the Aircraft Information List Screen:

| Item                                   | Event Description                                 | Notes                                                      |
| -------------------------------------- | ------------------------------------------------- | ---------------------------------------------------------- |
| ① Filter (Button)                      | Toggles the display of search options             |                                                            |
| ② List View / Preview (Button)         | Toggles the display of the detail screen          | Data will appear in the detail view when a row is selected |
| ③ List Row                             | Selects the clicked row                           |                                                            |
| ④ Display (Button)                     | Displays aircraft location on the map             | Disabled if location data is not registered                |
| ⑤ Update (Button)                      | Navigates to the Aircraft Update/Delete screen    | Disabled if the logged-in user is not a route operator     |
| ⑥ Reserve (Button)                     | Navigates to the Aircraft Reservation screen      | Disabled if the logged-in user is a related party          |
| ⑦ Aircraft Reservation List (Button)   | Navigates to the Aircraft Reservation List screen |                                                            |
| ⑧ New Registration (Button)            | Navigates to the Aircraft Registration screen     | Hidden if the logged-in user is not a route operator       |
| ⑨ Search (Button)                      | Performs a search for aircraft                    |                                                            |
| ⑩ Reset Search Conditions (Link Label) | Resets the entered search conditions              |                                                            |

<br>

#### Input Fields

* These are fields where input is allowed.

![](./image/機体情報一覧画面/機体情報一覧画面_検索オプション_項目.png)

<br>

* Descriptions of Input Fields ① to ⑧ on the Aircraft Information List Screen:

| Field                | Max Characters | Notes                          |
| -------------------- | -------------- | ------------------------------ |
| ① Aircraft Name      | 24             |                                |
| ② Manufacturer       | 24             |                                |
| ③ Serial Number      | 20             |                                |
| ④ Aircraft Type      | -              | Multiple selection allowed     |
| ⑤ Aircraft Certified | -              | Multiple selection not allowed |
| ⑥ DIPS Reg. Code     | 12             |                                |
| ⑦ Ownership Type     | -              | Multiple selection allowed     |
| ⑧ Owner ID           | 36             | Must be a UUID                 |

---

<div style="page-break-before:always"></div>

<div id="aircraftReg"/>

### Aircraft Registration Screen

* This screen is displayed when the logged-in user is a route operator.

![](./image/機体情報登録画面/機体情報登録画面_航路運営者.png)

<br>

* If the logged-in user is a flight operator or related party, this screen is not accessible.

<br>

#### Action Items

* These are items that trigger events when clicked.

![](./image/機体情報登録画面/機体情報登録画面_アクション項目.png)

<br>

* Descriptions of Action Items ① to ⑤ on the Aircraft Registration Screen:

| Item                | Action Description                           | Notes                       |
| ------------------- | -------------------------------------------- | --------------------------- |
| ① Browse (Button)   | Opens a folder                               |                             |
| ② Delete (Button)   | Deletes the set image                        | Disabled if no image is set |
| ③ Show Map (Button) | Displays the map dialog                      |                             |
| ④ Register (Button) | Registers the aircraft with the entered data |                             |
| ⑤ Back (Button)     | Navigates to the Aircraft Information List   |                             |

<br>

#### Input Fields

* These are fields where input is allowed.

![](./image/機体情報登録画面/機体情報登録画面_入力項目.png)

<br>

* Descriptions of Input Fields ① to ⑯ on the Aircraft Registration Screen:

| Field                     | Max Characters | Required | Notes                                                                                                                   |
| ------------------------- | -------------- | -------- | ----------------------------------------------------------------------------------------------------------------------- |
| ① Aircraft Image          | -              | ✕        | Max upload size: 2MB<br>Accepted formats: png, jpeg, heif                                                               |
| ② Aircraft ID             | -              | ✕        | Always disabled due to auto-numbering                                                                                   |
| ③ Aircraft Name           | 24             | ○        |                                                                                                                         |
| ④ Manufacturer            | 24             | ✕        |                                                                                                                         |
| ⑤ Serial Number           | 20             | ✕        |                                                                                                                         |
| ⑥ Aircraft Type           | -              | ✕        | \[Options]<br>Airplane<br>Rotorcraft (Helicopter)<br>Rotorcraft (Multirotor)<br>Rotorcraft (Other)<br>Glider<br>Airship |
| ⑦ Max Takeoff Weight (kg) | -              | ✕        | Unit: kg<br>Range: 0.000 to 1000.000<br>Once registered, cannot be left blank during updates                            |
| ⑧ Weight (kg)             | -              | ✕        | Unit: kg<br>Range: 0.000 to 1000.000<br>Once registered, cannot be left blank during updates                            |
| ⑨ Max Speed (km/h)        | -              | ✕        | Unit: km/h<br>Range: 0 to 1000<br>Once registered, cannot be left blank during updates                                  |
| ⑩ Max Flight Time (min)   | -              | ✕        | Unit: minutes<br>Range: 0 to 1000<br>Once registered, cannot be left blank during updates                               |
| ⑪ DIPS Registration Code  | 12             | ✕        |                                                                                                                         |
| ⑫ Aircraft Latitude       | -              | ✕        | Range: -90.00000000 to 90.00000000<br>Once registered, cannot be left blank during updates                              |
| ⑬ Aircraft Longitude      | -              | ✕        | Range: -180.0000000 to 180.0000000<br>Once registered, cannot be left blank during updates                              |
| ⑭ Ownership Type          | -              | ○        | \[Options]<br>Operator-owned aircraft<br>Rental aircraft                                                                |
| ⑮ Owner ID                | -              | ✕        | UUID format                                                                                                             |
| ⑯ Aircraft Certified      | -              | ✕        |                                                                                                                         |

---

<div style="page-break-before:always"></div>

<div id="aircraftEdit"/>

### Aircraft Information Update/Delete Screen

* This screen is displayed when the logged-in user is a route operator.

![](./image/機体情報更新削除画面/機体情報更新削除画面_航路運営者.png)

<br>

* If the logged-in user is a flight operator or related party, this screen is not accessible.

<br>

#### Action Items

* These are items that trigger events when clicked.

![](./image/機体情報更新削除画面/機体情報更新削除画面_アクション項目.png)

<br>

* Descriptions of Action Items ① through ⑥ on the Aircraft Information Update/Delete Screen:

| Item                | Action Description                     | Notes                       |
| ------------------- | -------------------------------------- | --------------------------- |
| ① Browse (Button)   | Opens a folder                         |                             |
| ② Delete (Button)   | Deletes the set image                  | Disabled if no image is set |
| ③ Show Map (Button) | Displays the map dialog                |                             |
| ④ Update (Button)   | Updates the aircraft with entered data |                             |
| ⑤ Delete (Button)   | Deletes the aircraft information       |                             |
| ⑥ Back (Button)     | Navigates to the Aircraft Info List    |                             |

<br>

#### Input Fields

* These are fields where input is allowed.

![](./image/機体情報更新削除画面/機体情報更新削除画面_入力項目.png)

<br>

* Descriptions of Input Fields ① through ⑯ on the Aircraft Information Update/Delete Screen:

| Field                     | Max Characters | Required | Notes                                                                                                                   |
| ------------------------- | -------------- | -------- | ----------------------------------------------------------------------------------------------------------------------- |
| ① Aircraft Image          | –              | ×        | Max upload size: 2 MB<br>Accepted formats: png, jpeg, heif                                                              |
| ② Aircraft ID             | –              | ×        | Always disabled (non-updatable)                                                                                         |
| ③ Aircraft Name           | 24             | ○        |                                                                                                                         |
| ④ Manufacturer            | 24             | ×        |                                                                                                                         |
| ⑤ Serial Number           | 20             | ×        |                                                                                                                         |
| ⑥ Aircraft Type           | –              | ×        | \[Options]<br>Airplane<br>Rotorcraft (Helicopter)<br>Rotorcraft (Multirotor)<br>Rotorcraft (Other)<br>Glider<br>Airship |
| ⑦ Max Takeoff Weight (kg) | –              | ×        | Unit: kg<br>Range: 0.000 – 1000.000<br>Once registered, cannot be left blank during updates                             |
| ⑧ Weight (kg)             | –              | ×        | Unit: kg<br>Range: 0.000 – 1000.000<br>Once registered, cannot be left blank during updates                             |
| ⑨ Max Speed (km/h)        | –              | ×        | Unit: km/h<br>Range: 0 – 1000<br>Once registered, cannot be left blank during updates                                   |
| ⑩ Max Flight Time (min)   | –              | ×        | Unit: minutes<br>Range: 0 – 1000<br>Once registered, cannot be left blank during updates                                |
| ⑪ DIPS Registration Code  | 12             | ×        |                                                                                                                         |
| ⑫ Aircraft Latitude       | –              | ×        | Range: –90.00000000 – 90.00000000<br>Once registered, cannot be left blank during updates                               |
| ⑬ Aircraft Longitude      | –              | ×        | Range: –180.0000000 – 180.0000000<br>Once registered, cannot be left blank during updates                               |
| ⑭ Ownership Type          | –              | ○        | \[Options]<br>Operator-owned aircraft<br>Rental aircraft                                                                |
| ⑮ Owner ID                | –              | ×        | UUID format                                                                                                             |
| ⑯ Aircraft Certified      | –              | ×        |                                                                                                                         |

---

<div style="page-break-before:always"></div>

<div id="aircraftReserveList"/>

### Aircraft Reservation List Screen

* This screen is displayed when the logged-in user is a route operator or flight operator.

![](./image/機体予約一覧画面/機体予約一覧画面_航路運営者.png)

<br>

* This screen is displayed when the logged-in user is a related party.

![](./image/機体予約一覧画面/機体予約一覧画面_関係者.png)

<br>

* Layout of the search options.

![](./image/機体予約一覧画面/機体予約一覧画面_検索オプション.png)

<br>

* Detail view screen.

![](./image/機体予約一覧画面/機体予約一覧画面_プレビュー表示.png)

<br>

#### List Display Items

* Data fields displayed in the list.

![](./image/機体予約一覧画面/機体予約一覧画面_一覧表示項目.png)

<br>

* Descriptions of List Display Items ① through ④ on the Aircraft Reservation List Screen:

| Item               | Description                                                | Notes                                                      |
| ------------------ | ---------------------------------------------------------- | ---------------------------------------------------------- |
| ① Reservation Time | The date and time of the aircraft reservation              | \[Display Format]<br>yyyy/MM/dd HH\:mm – yyyy/MM/dd HH\:mm |
| ② Aircraft ID      | Unique ID used to identify the aircraft                    |                                                            |
| ③ Aircraft Name    | Custom name given to the aircraft                          |                                                            |
| ④ Operator ID      | ID used for authentication and authorization in the system |                                                            |

<br>

#### Action Items

* These are items that trigger events when clicked.

![](./image/機体予約一覧画面/機体予約一覧画面_アクション項目1.png)

<br>

![](./image/機体予約一覧画面/機体予約一覧画面_アクション項目2.png)

<br>

* Descriptions of Action Items ① through ⑦ on the Aircraft Reservation List Screen:

| Item                                   | Event Description                                      | Notes                                                    |
| -------------------------------------- | ------------------------------------------------------ | -------------------------------------------------------- |
| ① Filter (Button)                      | Toggles the display of search options                  |                                                          |
| ② List View / Preview (Button)         | Toggles the display of the detail screen               | Data appears in the detail screen when a row is selected |
| ③ List Row                             | Selects the clicked row                                |                                                          |
| ④ Select (Button)                      | Displays the Aircraft Reservation Update/Delete dialog | Disabled if the logged-in user is a related party        |
| ⑤ Back (Button)                        | Navigates to the Aircraft Info List screen             |                                                          |
| ⑥ Search (Button)                      | Searches for reserved aircraft                         |                                                          |
| ⑦ Reset Search Conditions (Link Label) | Resets the entered search conditions                   |                                                          |

<br>

#### Input Fields

* These are fields where input is allowed.

![](./image/機体予約一覧画面/機体予約一覧画面_入力項目.png)

<br>

* Descriptions of Input Fields ① through ③ on the Aircraft Reservation List Screen:

| Field                    | Max Characters | Notes                                                             |
| ------------------------ | -------------- | ----------------------------------------------------------------- |
| ① Aircraft Name          | 24             |                                                                   |
| ② Reservation Start Date | –              | Use the calendar icon to select a date<br>Manual input is allowed |
| ③ Reservation End Date   | –              | Use the calendar icon to select a date<br>Manual input is allowed |


### Aircraft Information Update/Delete Screen

* This screen is displayed when the logged-in user is a **route operator**.

  ![](./image/機体情報更新削除画面/機体情報更新削除画面_航路運営者.png)

* If the logged-in user is a **flight operator** or **related party**, this screen is **not accessible**.

#### Action Items

* Interactive elements that trigger actions when clicked.

  ![](./image/機体情報更新削除画面/機体情報更新削除画面_アクション項目.png)

* Descriptions for Action Items ① through ⑥ on the Aircraft Information Update/Delete Screen:

  | Item              | Action Description                       | Notes                           |
  | ----------------- | ---------------------------------------- | ------------------------------- |
  | ① Browse (Button) | Opens a folder                           |                                 |
  | ② Delete (Button) | Deletes the selected image               | Disabled if no image is present |
  | ③ Show Map        | Displays the map dialog                  |                                 |
  | ④ Update (Button) | Updates aircraft with the entered data   |                                 |
  | ⑤ Delete (Button) | Deletes the aircraft information         |                                 |
  | ⑥ Back (Button)   | Returns to the Aircraft Information List |                                 |

#### Input Fields

* Fields that accept user input.

  ![](./image/機体情報更新削除画面/機体情報更新削除画面_入力項目.png)

* Descriptions of Input Items ① through ⑯ on the Aircraft Information Update/Delete Screen:

  | Field                     | Max Characters | Required | Notes                                                                                                                 |
  | ------------------------- | -------------- | -------- | --------------------------------------------------------------------------------------------------------------------- |
  | ① Aircraft Image          | –              | ×        | Max file size: 2 MB<br>Formats accepted: png, jpeg, heif                                                              |
  | ② Aircraft ID             | –              | ×        | Always disabled (non-editable)                                                                                        |
  | ③ Aircraft Name           | 24             | ○        |                                                                                                                       |
  | ④ Manufacturer            | 24             | ×        |                                                                                                                       |
  | ⑤ Serial Number           | 20             | ×        |                                                                                                                       |
  | ⑥ Aircraft Type           | –              | ×        | Options:<br>Airplane<br>Rotorcraft (Helicopter)<br>Rotorcraft (Multirotor)<br>Rotorcraft (Other)<br>Glider<br>Airship |
  | ⑦ Max Takeoff Weight (kg) | –              | ×        | Unit: kg<br>Range: 0.000 – 1000.000<br>Once registered, cannot be left blank during updates                           |
  | ⑧ Weight (kg)             | –              | ×        | Unit: kg<br>Range: 0.000 – 1000.000<br>Once registered, cannot be left blank during updates                           |
  | ⑨ Max Speed (km/h)        | –              | ×        | Unit: km/h<br>Range: 0–1000<br>Once registered, cannot be left blank during updates                                   |
  | ⑩ Max Flight Time (min)   | –              | ×        | Unit: minutes<br>Range: 0–1000<br>Once registered, cannot be left blank during updates                                |
  | ⑪ DIPS Registration Code  | 12             | ×        |                                                                                                                       |
  | ⑫ Aircraft Latitude       | –              | ×        | Range: –90.00000000 to 90.00000000<br>Once registered, cannot be left blank during updates                            |
  | ⑬ Aircraft Longitude      | –              | ×        | Range: –180.0000000 to 180.0000000<br>Once registered, cannot be left blank during updates                            |
  | ⑭ Ownership Type          | –              | ○        | Options:<br>Operator-owned aircraft<br>Rental aircraft                                                                |
  | ⑮ Owner ID                | –              | ×        | UUID format                                                                                                           |
  | ⑯ Aircraft Certified      | –              | ×        |                                                                                                                       |

---

<div style="page-break-before:always"></div>

---

### Aircraft Reservation List Screen

* Displayed for **route operators** or **flight operators**:

  ![](./image/機体予約一覧画面/機体予約一覧画面_航路運営者.png)

* Displayed for **related parties**:

  ![](./image/機体予約一覧画面/機体予約一覧画面_関係者.png)

* Search options layout:

  ![](./image/機体予約一覧画面/機体予約一覧画面_検索オプション.png)

* Detail preview view:

  ![](./image/機体予約一覧画面/機体予約一覧画面_プレビュー表示.png)

#### List Display Items

* Fields displayed in the reservation list.

  ![](./image/機体予約一覧画面/機体予約一覧画面_一覧表示項目.png)

* Descriptions of Items ① through ④ on the Aircraft Reservation List Screen:

  | Item               | Description                                            | Notes                                         |
  | ------------------ | ------------------------------------------------------ | --------------------------------------------- |
  | ① Reservation Time | Date and time of the aircraft reservation              | Format: yyyy/MM/dd HH\:mm – yyyy/MM/dd HH\:mm |
  | ② Aircraft ID      | Unique ID for identifying the aircraft                 |                                               |
  | ③ Aircraft Name    | Custom name assigned to the aircraft                   |                                               |
  | ④ Operator ID      | ID used for authentication/authorization in the system |                                               |

#### Action Items

* Interactive elements that trigger events when clicked.

  ![](./image/機体予約一覧画面/機体予約一覧画面_アクション項目1.png)

  ![](./image/機体予約一覧画面/機体予約一覧画面_アクション項目2.png)

* Descriptions of Action Items ① through ⑦:

  | Item                             | Action Description                                  | Notes                                            |
  | -------------------------------- | --------------------------------------------------- | ------------------------------------------------ |
  | ① Filter (Button)                | Toggles search options display                      |                                                  |
  | ② List View / Preview (Button)   | Toggles detail view display                         | Data shows in detail view when a row is selected |
  | ③ List Row                       | Selects the clicked row                             |                                                  |
  | ④ Select (Button)                | Shows the Aircraft Reservation Update/Delete dialog | Disabled if logged-in user is a related party    |
  | ⑤ Back (Button)                  | Navigates to the Aircraft Information List screen   |                                                  |
  | ⑥ Search (Button)                | Searches for reserved aircraft                      |                                                  |
  | ⑦ Reset Search Conditions (Link) | Resets entered search criteria                      |                                                  |

#### Input Fields

* Fields that accept user input.

  ![](./image/機体予約一覧画面/機体予約一覧画面_入力項目.png)

* Descriptions of Input Items ① through ③:

  | Field                    | Max Characters | Notes                             |
  | ------------------------ | -------------- | --------------------------------- |
  | ① Aircraft Name          | 24             |                                   |
  | ② Reservation Start Date | –              | Use calendar icon or manual entry |
  | ③ Reservation End Date   | –              | Use calendar icon or manual entry |

