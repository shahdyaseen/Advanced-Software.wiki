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
 * **Get**`/api/claims/USER/{id}`: get Claims By Id of user.
 * **Get**`/api/claims/ADMIN/status`: get Claims By Status for ADMIN.
 * **Get**`/api/claims/ADMIN/getAllClaims`: get All Claims in the system.
 * **Get**`/api/claims/COMPANY/totalClaimedAmount`: get the total Claimed Amount in the system.
 * **Put**`/api/claims/COMPANY/{id}/status`: update Claim Status by Id.


### DeliveryReviewController
* Endpoints
 * **POST**`/rental/{rentalId}`: Retrieves all materials or materials by type.
 * **POST** `/rentals/{rentalId}/reject`: Creates a new material.
