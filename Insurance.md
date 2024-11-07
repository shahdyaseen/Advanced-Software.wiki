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
### DeliveryController
* Endpoints
 * **POST**`/rental/{rentalId}`: Retrieves all materials or materials by type.
 * **POST** `/rentals/{rentalId}/reject`: Creates a new material.


### DeliveryReviewController
* Endpoints
 * **POST**`/rental/{rentalId}`: Retrieves all materials or materials by type.
 * **POST** `/rentals/{rentalId}/reject`: Creates a new material.
