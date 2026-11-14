
the tasks
1. update this pop-up notification 
![alt text](image.png)
to including below data:

    Nik: 

    Nama:

    Kode Mobil:
    

    Harap lakukan pengkinian data barcode BBM 

    query=
    select 

    *

    from ENTKENDARAAN where ATRNIKPENGEMUDI = <abatag dari user login>


(need to add the second pict of the task)
    ======
### Step 1: Database Setup
1. **Insert new transaction type into `EBTTY`:**
   - `ABTTYID`: `8074`
   - `ABTTYCD`: `DBBM` (Data Barcode BBM)
   - `ABTTYNM`: `Pengkinian Data Barcode BBM`

     
following the 'pengkinian-data-karyawan' first I insert new transaction type to EBTTY
<img width="1034" height="827" alt="image" src="https://github.com/user-attachments/assets/210b303d-3ac3-4f4c-8394-b256a98c6d06" /> <img width="932" height="643" alt="image" src="https://github.com/user-attachments/assets/42f78e5c-0284-47ca-a465-8413514bb5de" />




2. **Register a new check query in `EDBQ`:**
   - Query name: `getDialogPengkinianBarcodeBbm`
   - Logic: Look up `ENTKENDARAAN` by `ATRNIKPENGEMUDI = ?`, left join with `EBT` where `ABTTYID = 8074`.
   - Output: `nik`, `kdmobil`, `status` (`0` if not submitted yet, `1` if already submitted).

---

### Step 2: Frontend Pop-up in `PHomeWaxV2.vue`
1. On `mounted()`, call `GET /query/getDialogPengkinianBarcodeBbm?nik=...`
2. If `status === '0'` (not submitted):
   - Show popup with **NIK**, **Nama**, **Kode Mobil**, and message `"Harap lakukan pengkinian data barcode BBM"`.
   - Action button navigates to `#/PTrUpdBarcodeBbm`.
3. If `status === '1'` (already submitted) or not a driver:
   - Keep popup hidden.

---

### Step 3: New Upload Page & Backend API
1. **Frontend (`src/pages/PTrUpdBarcodeBbm.vue`):**
   - Read-only fields: NIK, Nama, Kode Mobil.
   - File/Camera input: Image of Barcode BBM.
   - Submit button hits the backend.
2. **Backend (`lib/perl/DCAF/Controller/Mobile.pm`):**
   - Save the image to photo storage.
   - Insert new row into `EBT` with `ABTTYID = 8074`, linking the driver NIK, car code, and image path.

