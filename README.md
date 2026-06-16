#include <vector>
#include <iostream>
#include <string>
#include <fstream>   // For file saving/loading
#include <map>       // For ID-based lookups
#include <algorithm> // For sorting rankings
#include <iomanip>   // For beautiful table reports
#include <memory>    // For smart pointers (Optional/Advanced)
using namespace std;
// =============================Base class===============================
class user {
protected:
	int id;
	string username;
	string password;
	string role; 
public:
	user(int ID, string UserName, string Password, string Role) {
		id = ID;
		username = UserName;
		password = Password;

		role = Role;
	}
	int getID() const { return id; }
	string getUserName() const { return username; }
	string getPassword() const { return password; }
	string getRole() const { return role; } 
	virtual void displayMenue() {
		cout << "ID : " << id << endl;
		cout << "Username : " << username << endl;
		cout << "Role : " << role << endl;
	}
};
// =======================Inheritance class ==============
class student : public user {
public:
	student(int ID, string UserName, string Password) : user(ID, UserName, Password, "Student") {}
	void displayMenue() override {
		user::displayMenue();
		cout << "Welcome to the Student Menu!" << endl;
	}
};
class instractor : public user {
public:
	instractor(int ID, string UserName, string Password) :user(ID, UserName, Password, "Instractor") {}
	void displayMenue() override {
		user::displayMenue();
		cout << "Welcome to the Instractor Menue ! " << endl;
	}
};
class admin :public user {
public:
	admin(int ID, string UserName, string Password) : user(ID, UserName, Password, "Admin") {}
	void displayMenue() override {
		user::displayMenue();
		cout<<" Welcome to the Admin Menue ! " << endl;
	}
};
//====================Authentication================
class authentcation {
public:
	bool login( const string Username, const string Password, vector<user*>& users) {
		for (auto& u : users) {
			if ( u && u->getUserName() == Username && u->getPassword() == Password) {
				cout << "Login successful! Welceme " << u->getUserName() << "!" << endl;
				return true;
			}
			cout << " Invalid user name or password . pleas tr again . " << endl;
			return false;
		}
	}
};
//======================Course management=================
class course {
private:
	int courseID;
	string courseName;
	string instractorName;
	int capacity;
	vector<student*> enrolledStudents;
public:
	course(int courseid, string coursename, string instractorname, int Capacity) {
		courseID = courseid;
		courseName = coursename;
		instractorName = instractorname;;
		capacity = Capacity;
	}
	course() : courseID(0), courseName(""), instractorName(""), capacity(0) {}
	bool enrollStudent(student* s) {
		if (enrolledStudents.size() < capacity) {
			enrolledStudents.push_back(s);
			cout << "Student " << s->getUserName() << " enrolled in " << courseName << endl;
			return true;
		}
		else {
			cout << "Course is full. Cannot enroll student " << s->getUserName() << endl;
			return false;
		}
	}
	void displayCourseInfo() {
		cout << " Course ID: " << courseID << endl;
		cout << "Course Name: " << courseName << endl;
		cout << " Instractor Name : " << instractorName << endl;
	}

	// Add accessors so other top-level classes can use course data
	int getCourseID() const { return courseID; }
	string getCourseName() const { return courseName; }
	string getInstractorName() const { return instractorName; }
	int getCapacity() const { return capacity; }
	int getEnrolledCount() const { return static_cast<int>(enrolledStudents.size()); }
};

//====================Submission and grading=================
class submission {
public:
	int studentID;
	string submissionContent;
	float marks;
	string feedback;
	bool isGraded;

	submission(int sID, string content)
		: studentID(sID), submissionContent(content), marks(0), feedback(""), isGraded(false) {
	}
};

class asssignment: public submission{
private:
	string assignmentID;
	string title;
	float maxMarks;

public:
	asssignment(int sID, string content, string aID, string aTitle, float aMaxMarks)
		: submission(sID, content), assignmentID(aID), title(aTitle), maxMarks(aMaxMarks) {
	}
	bool gradeAssignment(float marks, string feadback) {
		if (submission::isGraded) {
			cout << " Assignment already graded . " << endl;
			cout << " Grading Assignment: " << title << endl;
			cout << " Student ID: " << studentID << endl;
			cout << " Marks: " << marks << "/" << maxMarks << endl;
			return true;
		}
		else{
			cout << "[Error] Submission not found for this student.\n";
			return false;
		}
	}
};
//====================Analytic and Reporting=================
class analtic{
public:
	void generateReport(const vector<course*>& courses) {
		cout << "Course Report:\n";
		for (const auto& course : courses) {
			course->displayCourseInfo();
			cout << " Enrolled Students: " << course->getEnrolledCount() << endl;
			cout << "-----------------------------\n";
		}
	}
};
//====================File handling=================
class fileHandler {
public:
	void saveData(const vector<user*>& users, const vector<course*>& courses) {
		ofstream outFile("data.txt");
		if (outFile.is_open()) {
			outFile << users.size() << endl;
			for (const auto& user : users) {
				outFile << user->getID() << " " << user->getUserName() << " " << user->getPassword() << " " << user->getRole() << endl;
			}
			outFile << courses.size() << endl;
			for (const auto& course : courses) {
				outFile << course->getCourseID() << " " << course->getCourseName() << " " << course->getInstractorName() << " " << course->getCapacity() << endl;
			}
			outFile.close();
			cout << "Data saved successfully.\n";
		}
		else {
			cout << "Unable to open file for saving data.\n";
		}
	}
};
//=====================Main funcation===================
int main() {
	vector<user*> users;
	vector<course*> courses;
	// Create some users
	users.push_back(new student(1, "Alice", "password123"));
	users.push_back(new instractor(2, "Bob", "password456"));
	users.push_back(new admin(3, "Charlie", "adminpass"));
	// Create some courses
	courses.push_back(new course(101, "Math 101", "Bob", 30));
	courses.push_back(new course(102, "Physics 101", "Bob", 25));
	// Simulate login
	authentcation auth;
	auth.login("Alice", "password123", users);
	// Enroll Alice in Math 101
	courses[0]->enrollStudent(static_cast<student*>(users[0]));
	// Generate report
	analtic analytics;
	analytics.generateReport(courses);
	// Save data to file
	fileHandler fileHandler;
	fileHandler.saveData(users, courses);
	// Clean up dynamically allocated memory (for simplicity)
	for (auto& user : users) {
		delete user;
	}
	for (auto& course : courses) {
		delete course;
	}
	return 0;
}