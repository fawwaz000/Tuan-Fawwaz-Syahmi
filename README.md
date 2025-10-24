#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

struct Subject {
    string name;
    int credit;
    float mark;
    char grade;
};

struct Student {
    string name;
    int age;
    float cpa;
    Subject subjects[5];
    int subjectCount;
};

void inputStudent(Student &s);
void inputSubject(Subject &sub);
char calculateGrade(float mark);
void displayStudent(const Student &s);

int main() {
    Student students[10];
    int totalStudents;

    cout << "Enter number of students (max 10): ";
    cin >> totalStudents;

    if (totalStudents > 10 || totalStudents <= 0) {
        cout << "Invalid number of students!" << endl;
        return 0;
    }

    for (int i = 0; i < totalStudents; i++) {
        cout << "\n=== Enter details for Student " << i + 1 << " ===" << endl;
        inputStudent(students[i]);
    }

    cout << "\n\n========= STUDENT INFORMATION =========" << endl;
    for (int i = 0; i < totalStudents; i++) {
        displayStudent(students[i]);
    }

    return 0;
}

void inputStudent(Student &s) {
    cout << "Enter student name: ";
    cin.ignore();
    getline(cin, s.name);
    cout << "Enter age: ";
    cin >> s.age;

    cout << "Enter number of subjects (max 5): ";
    cin >> s.subjectCount;

    if (s.subjectCount > 5 || s.subjectCount <= 0) {
        cout << "Invalid number of subjects!" << endl;
        s.subjectCount = 0;
        return;
    }

    float totalMarks = 0;
    int totalCredits = 0;

    for (int i = 0; i < s.subjectCount; i++) {
        cout << "\n--- Subject " << i + 1 << " ---" << endl;
        inputSubject(s.subjects[i]);
        totalMarks += s.subjects[i].mark;
        totalCredits += s.subjects[i].credit;
    }

    s.cpa = (totalMarks / s.subjectCount) / 25;
}

void inputSubject(Subject &sub) {
    cout << "Enter subject name: ";
    cin.ignore();
    getline(cin, sub.name);

    cout << "Enter credit hours: ";
    cin >> sub.credit;

    do {
        cout << "Enter mark (0 - 100): ";
        cin >> sub.mark;

        if (sub.mark < 0 || sub.mark > 100) {
            cout << "Invalid mark! Please enter between 0 and 100." << endl;
        }
    } while (sub.mark < 0 || sub.mark > 100);

    sub.grade = calculateGrade(sub.mark);
}

char calculateGrade(float mark) {
    if (mark >= 85) return 'A';
    else if (mark >= 70) return 'B';
    else if (mark >= 55) return 'C';
    else if (mark >= 40) return 'D';
    else return 'F';
}

void displayStudent(const Student &s) {
    cout << "\n------------------------------------------" << endl;
    cout << "Name: " << s.name << endl;
    cout << "Age: " << s.age << endl;
    cout << fixed << setprecision(2);
    cout << "CPA: " << s.cpa << endl;

    cout << "\nSubjects:" << endl;
    cout << left << setw(20) << "Subject Name" << setw(10) << "Credit" 
         << setw(10) << "Mark" << setw(10) << "Grade" << endl;

    for (int i = 0; i < s.subjectCount; i++) {
        cout << left << setw(20) << s.subjects[i].name 
             << setw(10) << s.subjects[i].credit 
             << setw(10) << s.subjects[i].mark 
             << setw(10) << s.subjects[i].grade << endl;
    }
    cout << "------------------------------------------" << endl;
}
