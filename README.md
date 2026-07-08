#include <iostream>
#include <vector>
#include <string>
#include <iomanip>


struct TimelineData {
    int year;
    double traditionalRetailValue; 
    double amazonValue;             
    std::string stage;
};

int main() {
  ]
    std::vector<TimelineData> lifecycle = {
       
        {1995, 85.0, 5.0,  "Stage 1: Foothold"},
        {1998, 90.0, 15.0, "Stage 1: Foothold"},
        
       
        {2000, 88.0, 28.0, "Stage 2: Trajectory Shift"},
        {2004, 82.0, 38.0, "Stage 2: Trajectory Shift"},
        
        
        {2007, 75.0, 58.0, "Stage 3: Crossover Point"},  
        {2009, 66.0, 66.0, "Stage 3: Crossover Point"}, 
        
        {2012, 50.0, 85.0, "Stage 4: Market Leader"},   bankruptcy (2011) [cite: 42]
        {2015, 36.0, 92.0, "Stage 4: Market Leader"},
        {2018, 24.0, 100.0,"Stage 4: Market Leader"},
        {2020, 18.0, 110.0,"Stage 4: Market Leader"},
        {2025, 6.0,  136.0,"Stage 4: Market Leader"}
    };

   
    std::cout << "=========================================================================\n";
    std::cout << "        CHRISTENSEN'S DISRUPTIVE INNOVATION LIFE CYCLE (AMAZON)          \n";
    std::cout << "=========================================================================\n";
    std::cout << std::left 
              << std::setw(8)  << "Year" 
              << std::setw(25) << "B&N (Incumbent)" 
              << std::setw(20) << "Amazon (Entrant)" 
              << "Disruption Stage\n";
    std::cout << "-------------------------------------------------------------------------\n";

    for (const auto& data : lifecycle) {
        std::cout << std::left 
                  << std::setw(8)  << data.year 
                  << std::setw(25) << data.traditionalRetailValue 
                  << std::setw(20) << data.amazonValue 
                  << data.stage << "\n";
    }
    std::cout << "=========================================================================\n\n";

  
    std::cout << "--- COPY THE CSV BELOW TO PLOT THE GRAPH ---\n";
    std::cout << "Year,Traditional Retail (Barnes & Noble),Amazon,Stage\n";
    for (const auto& data : lifecycle) {
        std::cout << data.year << "," 
                  << data.traditionalRetailValue << "," 
                  << data.amazonValue << "," 
                  << "\"" << data.stage << "\"\n";
    }

    return 0;
}
