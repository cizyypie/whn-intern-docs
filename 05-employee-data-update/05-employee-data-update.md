
### Step 1: Database Setup
1. **Insert new transaction type into `EBTTY`:**
   - `ABTTYID`: `8074`
   - `ABTTYCD`: `DBBM` (Data Barcode BBM)
   - `ABTTYNM`: `Pengkinian Data Barcode BBM`

     
following the 'pengkinian-data-karyawan' first I insert new transaction type to EBTTY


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

#### Pop-up Notification on the Homepage
   <img width="704" height="512" alt="image" src="https://github.com/user-attachments/assets/c546a83c-b60e-483e-8bf3-d73369747394" />
   
#### Redirect to Pengkinian Data Barcode BBM (PTrUpdBarcodeBbm.vue)
   <img width="972" height="487" alt="image" src="https://github.com/user-attachments/assets/d037eb7b-6933-467b-a5be-e970282e9e04" />
   
#### Success Notification
   <img width="741" height="175" alt="image" src="https://github.com/user-attachments/assets/703ac6bd-95cf-4ec2-a92a-b167d39dfa5a" />
   




