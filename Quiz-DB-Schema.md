# Database Schema

## Categories
##### name, string

## Quizzes
##### name, string
##### timestamps

## Questions
##### question, string
##### score, integer
##### quiz_id => quiz.id

## Options
##### opt name, string
##### is_answer, boolean
##### question_id => question.id

## Quiz Categories
##### quiz_id => quiz.id
##### category_id => category.id

## User
##### username, string
##### email, email
##### password, password

## Submission
##### score, integer
##### timestamps
##### quiz_id => quiz.id
##### user_id => user.id

## Quest Submission
##### option, string
##### question_id, integer
##### submission_id => submission.id