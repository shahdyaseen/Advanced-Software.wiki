##  Overview
This feature helps in securing products from damage and destruction and preserving the rights of their original owner by contracting with insurance companies to guarantee their repair when damaged.

##  Models


### InsuranceClaim:
* **Attributes**
* `id` unique identifier.
* `insurancePolicy,amountClaimed,status,description,created_at,updated_at`

###  InsurancePolicy:
* **Attributes**
* `id` unique identifier.
* `rental_id,policyNumber,coverageAmount,premium,provider,status,createdAt,updatedAt`

##  Repositories
* `InsuranceClaimRepository`
Provides CRUD operations for Insurance Claim.


* `InsurancePolicyRepository`
Provides CRUD operations for Insurance Policy.

##  Services
###  InsuranceClaimService
**Methods:**
* `createClaim`
* `getAllClaims`
* `getClaimById`
* `updateClaimStatus`
* `updateClaimDescription`
* `REJECTEDClaim`
* `getClaimsByUser`
* `getClaimsByStatus`
* `getTotalClaimedAmount`



###  InsurancePolicyService
**Methods:**
* `createPolicy`
* `getAllPolicies`
* `getPolicyById`
* `updatePolicyStatus`
* `deletePolicy`
* `updatePolicyDetails`
* `findPoliciesByStatus`
* `updateCoverageAmount`

##  Controllers
### InsuranceClaimController
* Endpoints
 * **POST**`/api/claims/USER/createClaim`: Creates a new Claim.
 * **PUT**`/api/claims/USER/{id}/updateDescription`: update Description of claim.
 * **PUT**`/api/claims/COMPANY/{id}/REJECTED`: REJECT the claim.
 * **GET**`/api/claims/USER/{id}`: get Claims By Id of user.
 * **GET**`/api/claims/ADMIN/status`: get Claims By Status for ADMIN.
 * **GET**`/api/claims/ADMIN/getAllClaims`: get All Claims in the system.
 * **GET**`/api/claims/COMPANY/totalClaimedAmount`: get the total Claimed Amount in the system.
 * **PUT**`/api/claims/COMPANY/{id}/status`: update Claim Status by Id.


### InsurancePolicyController
* Endpoints
 * **POST**`/api/policies/USER/createPolicy`: Creates a new Policy.
 * **GET**`/api/policies/ADMIN/getAllPolicies`: get all Policies .
 * **GET**`/api/policies/ADMIN/getPolicyById/{id}`: get Policie by Id.
 * **PUT**`/api/policies/COMPANY/{id}/status`: update Policy Status.
 * **DELETE**`/api/policies/COMPANY/deletePolicy/{id}`: delete Policy by Id.
 * **PUT**`/api/policies/USER/{id}/updateDetails`: update Policy Details.
 * **GET**`/api/policies/ADMIN/findByStatus`: find Policies by Status for ADMIN.
 * **GET**`/api/policies/COMPANY/findByStatus`: find Policies by Status for COMPANY.
 * **PUT**`/api/policies/COMPANY/{id}/updateCoverageAmount`: update Coverage Amount by COMPANY.

