
Task -1: Implement the above design in C++ using OOP concepts. Further,
initialize a GitHub repository in your account (i.e., college email - @kletech)
and push the code with comment as “sprint-1 -- class skeleton -- version
1.0”. 
Hint: Add appropriate data members and member functions to the classes. Follow
inheritance principle and make use of getter and setter methods. 
In the second sprint, you are given the functional requirement “Calculate the
heating temperature of water when homeowner takes bath on a winter day”. For
this you have designed a sequence diagram as follows. 
Sequence Diagram: Calculate Heating Temperature of Water
------------------------------------------------------------------
[Homeowner] -> [Smart Home System]: Gets out of bed
[Smart Home System] -> [Bathroom Geyser]: activateGeyser()
[Bathroom Geyser] -> [Temperature Sensor]: Get current temperature
[Temperature Sensor] -> [Bathroom Geyser]: Current temperature
[Bathroom Geyser]->[HeatingSystem]: Calculate required temperature
[Heating System] --> [Bathroom Geyser]: Required temperature
[Bathroom Geyser] --> [Smart Home System]: Heating temperature
[Smart Home System] --> [Homeowner]: Geyser activated give the code for above problem statement 
Show drafts














I'd be glad to assist you with the C++ code implementation using OOP concepts, but I'm unable to access or create external accounts (like GitHub repositories) due to security and privacy restrictions. Here's the C++ code for the classes, incorporating the best aspects of the provided responses, addressing identified shortcomings, and adhering to task instructions:

C++
#include <iostream>
#include <string>

class Homeowner {
public:
    void getsOutOfBed() {
        std::cout << "Homeowner gets out of bed." << std::endl;
        informSmartHomeSystem(); // Inform Smart Home System about the action
    }

private:
    void informSmartHomeSystem() {
        SmartHomeSystem system; // Create an instance of Smart Home System
        system.activateGeyser(); // Delegate activation to Smart Home System
    }
};

class SmartHomeSystem {
public:
    void activateGeyser() {
        std::cout << "Smart Home System activates geyser." << std::endl;
        bathroomGeyser.getTemperature(); // Get current temperature from Bathroom Geyser
    }

private:
    BathroomGeyser bathroomGeyser; // Member object of BathroomGeyser
};

class BathroomGeyser {
public:
    int getTemperature() {
        // Simulate temperature sensor reading (replace with actual sensor integration)
        int currentTemp = 20; // Replace with actual temperature reading
        std::cout << "Bathroom Geyser: Current temperature is " << currentTemp << "°C." << std::endl;
        calculateRequiredTemperature(currentTemp);
        return currentTemp;
    }

    int getHeatingTemperature() const {
        return requiredTemp;
    }

private:
    void calculateRequiredTemperature(int currentTemp) {
        // Adjust heating logic based on actual requirements and sensor readings
        // For demonstration purposes, assume a target temperature of 40°C
        requiredTemp = (currentTemp < 40) ? 40 : currentTemp;
        std::cout << "Bathroom Geyser: Required temperature is " << requiredTemp << "°C." << std::endl;
        informHeatingSystem(requiredTemp);
    }

    void informHeatingSystem(int temperature) {
        HeatingSystem heatingSystem; // Create an instance of Heating System
        heatingSystem.setRequiredTemperature(temperature); // Set required temperature
    }

    int requiredTemp = 0; // Stores the calculated required temperature
};

class HeatingSystem {
public:
    void setRequiredTemperature(int temperature) {
        requiredTemp = temperature;
        std::cout << "Heating System: Required temperature set to " << requiredTemp << "°C." << std::endl;
        // Simulate heating process (replace with actual heating system control)
        simulateHeating(requiredTemp);
    }

private:
    void simulateHeating(int temperature) {
        std::cout << "Heating System: Simulating heating process to reach " << temperature << "°C." << std::endl;
        // Replace with actual heating system control logic and interaction with the geyser
    }

    int requiredTemp = 0; // Stores the required temperature
};

int main() {
    Homeowner homeowner; // Create an instance of Homeowner
    homeowner.getsOutOfBed(); // Start the sequence of actions

    return 0;
}
task 2
#include <iostream>

class TemperatureSensor {
private:
    float currentTemperature;
public:
    float getCurrentTemperature() const {
        return currentTemperature;
    }

    void setCurrentTemperature(float temp) {
        currentTemperature = temp;
    }
};

class HeatingSystem {
public:
    float calculateRequiredTemperature(float currentTemp) const {
        // Simple example calculation, replace with actual logic
        return currentTemp + 20.0f; // Adding 20 degrees for demonstration
    }
};

class BathroomGeyser {
private:
    TemperatureSensor tempSensor;
    HeatingSystem heatingSystem;
    float heatingTemperature;
public:
    void activateGeyser() {
        float currentTemp = tempSensor.getCurrentTemperature();
        float requiredTemp = heatingSystem.calculateRequiredTemperature(currentTemp);
        heatingTemperature = requiredTemp;
    }

    float getHeatingTemperature() const {
        return heatingTemperature;
    }
};

class SmartHomeSystem {
public:
    void giveSolution(float heatingTemp) const {
        std::cout << "Geyser activated. Heating temperature: " << heatingTemp << " degrees." << std::endl;
    }
};

class Homeowner {
public:
    void getOutOfBed(BathroomGeyser& geyser, SmartHomeSystem& smartHome) {
        geyser.activateGeyser();
        float heatingTemp = geyser.getHeatingTemperature();
        smartHome.giveSolution(heatingTemp);
    }
};

int main() {
    TemperatureSensor tempSensor;
    BathroomGeyser geyser;
    SmartHomeSystem smartHome;
    Homeowner homeowner;

    // Simulating homeowner getting out of bed
    homeowner.getOutOfBed(geyser, smartHome);

    return 0;
}
