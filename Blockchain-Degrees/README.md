# Academic Credential Management System

A decentralized smart contract platform built on the Stacks blockchain for managing educational courses, tracking student progress, issuing verifiable certificates, and maintaining academic achievements.

## Overview

This smart contract provides a comprehensive system for educational institutions to manage their courses and credentials on the blockchain. It enables transparent, immutable record-keeping of academic achievements, course enrollments, and certificate issuance.

## Key Features

### Course Management
- Create and manage educational courses with detailed metadata
- Set prerequisites, enrollment capacity, and credit hours
- Control course activation status
- Track current enrollment numbers

### Student Enrollment
- Register students for courses with prerequisite verification
- Pay enrollment fees in STX tokens
- Track completion progress and status
- Maintain comprehensive student profiles

### Achievement System
- Define custom achievement types with point values
- Grant achievements to students with verification
- Track student experience points and academic levels
- Category-based achievement organization

### Certificate Issuance
- Generate verifiable digital certificates for course completion
- Include final scores and letter grades
- Create unique certificate hashes for authentication
- Support certificate revocation when necessary

### Review System
- Allow students to rate completed courses
- Submit written feedback
- Track instructor performance metrics

## Contract Constants

### Error Codes
- `ERR-UNAUTHORIZED-ACCESS (u1000)`: Insufficient permissions
- `ERR-RESOURCE-NOT-FOUND (u1001)`: Requested resource does not exist
- `ERR-DUPLICATE-ENTRY-EXISTS (u1002)`: Entry already exists
- `ERR-INVALID-INPUT-DATA (u1003)`: Invalid input parameters
- `ERR-INSUFFICIENT-BALANCE (u1004)`: Insufficient STX balance
- `ERR-COURSE-INACTIVE (u1005)`: Course is not active
- `ERR-PREREQUISITES-NOT-MET (u1006)`: Prerequisites not completed
- `ERR-ACHIEVEMENT-DISABLED (u1007)`: Achievement is disabled
- `ERR-SCORE-OUT-OF-RANGE (u1008)`: Score outside valid range
- `ERR-ENROLLMENT-CAPACITY-REACHED (u1009)`: Course is full

### Operational Constants
- Minimum passing score: 60
- Maximum possible score: 100
- Maximum title length: 100 characters
- Maximum description length: 500 characters
- Default enrollment fee: 1,000,000 microSTX

## Public Functions

### Course Management

#### register-new-course
Creates a new course in the system.

Parameters:
- `course-title` (string-ascii 100): Course title
- `course-description` (string-ascii 500): Detailed description
- `credit-value` (uint): Credit hours
- `difficulty-level` (string-ascii 20): Difficulty rating
- `prerequisite-courses` (list 10 uint): List of prerequisite course IDs
- `enrollment-capacity` (uint): Maximum number of students

Returns: Course ID

#### modify-course-details
Updates existing course information (instructor only).

Parameters:
- `course-id` (uint): Course identifier
- `updated-title` (string-ascii 100): New title
- `updated-description` (string-ascii 500): New description
- `activation-status` (bool): Active/inactive status

### Student Operations

#### register-student-enrollment
Enrolls a student in a course.

Parameters:
- `course-id` (uint): Course to enroll in

Requirements:
- Course must be active
- Prerequisites must be completed
- Enrollment capacity not reached
- Sufficient STX balance for fee

#### record-student-progress
Updates student progress in a course (instructor only).

Parameters:
- `student-address` (principal): Student's address
- `course-id` (uint): Course identifier
- `progress-percentage` (uint): Progress (0-100)

#### submit-course-feedback
Submit a rating and review for a completed course.

Parameters:
- `course-id` (uint): Course identifier
- `rating-value` (uint): Rating (1-5)
- `written-feedback` (optional string-ascii 300): Optional review text

### Achievement System

#### define-new-achievement
Creates a new achievement type (admin only).

Parameters:
- `achievement-title` (string-ascii 100): Achievement name
- `achievement-description` (string-ascii 500): Description
- `category-name` (string-ascii 50): Category
- `point-value` (uint): Experience points awarded
- `eligibility-criteria` (string-ascii 300): Requirements

#### grant-student-achievement
Awards an achievement to a student.

Parameters:
- `student-address` (principal): Student's address
- `achievement-id` (uint): Achievement identifier
- `performance-score` (uint): Score achieved
- `additional-notes` (optional string-ascii 200): Optional notes

### Certificate Management

#### generate-course-certificate
Issues a digital certificate for course completion.

Parameters:
- `student-address` (principal): Student's address
- `course-id` (uint): Course identifier
- `final-score` (uint): Final score (must be >= 60)
- `letter-grade` (string-ascii 10): Letter grade

Returns: Certificate ID

#### invalidate-certificate
Revokes a previously issued certificate.

Parameters:
- `certificate-id` (uint): Certificate to revoke

### Administrative Functions

#### activate-maintenance-mode
Enables maintenance mode (admin only).

#### deactivate-maintenance-mode
Disables maintenance mode (admin only).

#### adjust-enrollment-fee
Updates the course enrollment fee (admin only).

Parameters:
- `updated-fee` (uint): New fee amount

#### grant-instructor-verification
Verifies an instructor account (admin only).

Parameters:
- `instructor-address` (principal): Instructor to verify

## Read-Only Functions

### fetch-course-details
Retrieves complete course information.

### fetch-enrollment-details
Gets student enrollment data for a specific course.

### fetch-achievement-details
Returns achievement template information.

### fetch-student-achievement
Retrieves a student's earned achievement record.

### fetch-certificate-details
Gets certificate information.

### fetch-student-profile
Returns comprehensive student profile data including:
- Accumulated credits
- Total achievements
- Experience points
- Academic level
- Reputation score

### fetch-instructor-profile
Returns instructor profile information.

### fetch-course-review
Retrieves student review for a course.

### fetch-platform-statistics
Returns platform-wide statistics and configuration.

### authenticate-certificate
Verifies certificate validity and returns authentication details.

## Data Structures

### Student Profile
- Accumulated credits
- Total achievements earned
- Experience points
- Academic level (1-5)
- Registration timestamp
- Recent activity timestamp
- Reputation score

### Course Record
- Title and description
- Instructor address
- Credit hours
- Difficulty rating
- Prerequisites list
- Enrollment capacity and current count
- Active status
- Creation and update timestamps

### Certificate Record
- Recipient address
- Associated course
- Issuer address
- Final grade and score
- Issuance timestamp
- Unique verification hash
- Revocation status

## Academic Level System

Students progress through academic levels based on experience points:
- Level 1: 0-499 points
- Level 2: 500-1,999 points
- Level 3: 2,000-4,999 points
- Level 4: 5,000-9,999 points
- Level 5: 10,000+ points

## Usage Example

### Creating a Course
```clarity
(contract-call? .academic-system register-new-course
  "Introduction to Blockchain"
  "Learn the fundamentals of blockchain technology"
  u3
  "Beginner"
  (list)
  u50
)
```

### Enrolling in a Course
```clarity
(contract-call? .academic-system register-student-enrollment u1)
```

### Issuing a Certificate
```clarity
(contract-call? .academic-system generate-course-certificate
  'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM
  u1
  u85
  "B+"
)
```