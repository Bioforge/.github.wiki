# Conventions
Our software developer team follows some coding standards. Those standards must be maintained among all the repository of Bioforge. The rules are given below:

1. In your `server.js` file that holds all your routes and host your application on some port, you should write the code as shown bellow:
```
const app = express();

// Require the patient, doctor routes file
const patientRoutes = require("./routes/patient.routes.js");
const doctorRoutes = require("./routes/doctor.routes.js");

// Use the routes
app.use("/api/patient", patientRoutes);
app.use("/api/doctor", doctorRoutes);
```
2. Inside your route file you should declare the routes as shown below:
```
const router = express.Router();
const patientCtrl = require("../controllers/patient.controllers.js);

// Get patient by his/her id
router.route("/:id").get(patientCtrl.getPatientById);

module.exports = router;
```
3. Always use arrow functions for writing controllers. In the response you should send JSON data with three properties, they are success, message and data. And use JSDoc comments in your controllers. The format is given below:
```
/**
 * Get Patient By ID
 * @async
 * @method
 * @description - finds a patient using patient id
 * @param {object} req - request object
 * @param {object} res - response object
 * @returns {JSON} - returns patient information with success and message
 * @throws {NotFoundError} - throws an error when the request can't be made
 */
const getPatientById = async (req, res) => {
    try{
        const id = req.params.id;
        const patient = await Patient.find(by_the_id(id)) // follow the ORM structure
        
        if(patient) res.status(200).json({ success: true, message: "Patient Found", data: patient });
        else res.status(200).json({ success: true, message: "No Patient Exist With The Given ID", data: patient });
    } catch (error) {
        res.status(401).json({ success: false, message: "Error Getting Patient With ID", error: error })
    }
}

module.exports = {
    getPatientById,
};
```
4. Don't use more than one new line break:
```
// Example of bad way of writing the code
let someVar = "Hey, welcome to the coding convention";
|
|
let moreThanOneLineBreak = "Hey, don't use more than one line break";

// Example of good way of writing the code
let someVar = "Hey, welcome to the coding convention";
|
let moreThanOneLineBreak = "Hey, thanks for using just one line break";
```
5. For each HTTP request you should use a prefix in your controller name. For example, if you create routes for patient then the controller names should be written as shown below:

| HTTP Requests | Prefix | Example                     |
| ------------- | ------ | --------------------------- |
| GET           | get    | getPatients, getPatientByID |
| POST          | create | createPatient               |
| PUT           | update | updatePatient               |
| DELETE        | delete | deletePatient               |

6. For GET requests, if you send one parameter then use params and for more than one use query. Follow the examples below:
```
// Some patient route where you need to get the patient using his id
// So we just need to send one parameter, that's why we are using params
router.route("/:id")

// This id can be extracted as
const id = req.params.id

// In case you want to send more that just id, use query
// In the request use it like
const request = "localhost:8000/api/patient?id=123&name=Test&age=24&department=Medicine"
let response = await fetch(request, {
    method: "GET",
    headers: {
        Accept: "application/json",
       "Content-Type": "application/json",
    },
});

// Now to extract these information you can use req.query
const { id, name, age, department } = req.query;
```
7. Don't mix POST and PUT requests. Use POST only for creating a record and PUT for updating a record.
8. Remove unnecessary comments and console logs from your code after you are done debugging
9. Use ES6 built in functions for looping through any array. Follow the example below:
```
const arr = [1, 2, 3, 4, 5];

// Use forEach loop instead of general for loop
arr.forEach(value => {
    console.log(value);
})
```