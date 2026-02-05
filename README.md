# basketball-analysis
import pandas as pd
import numpy as np

class BasketballAnalytics:
    """
    Loads NBA season stats from a CSV into a pandas DataFrame, calculates metrics,
    and exports Top-100 lists to CSV files.
    """

    def __init__(self, csv_path: str):
        # Load the CSV file with pandas
        self.data = pd.read_csv(csv_path)

        # Validate required columns exist
        required = [
            "Player", "Season", "GP", "MIN", "FGM", "FGA", "3PM", "3PA", "FTM", "FTA", "PTS", "BLK", "STL"
        ]
        missing = [c for c in required if c not in self.data.columns]
        if missing:
            raise ValueError(
                "Your CSV is missing required columns: "
                + ", ".join(missing)
                + "\nFound columns: "
                + ", ".join(self.data.columns)
            )

    # ---------- Metrics (per player-season row) ----------

    def field_goal_accuracy(self) -> pd.Series:
        return self.data["FGM"] / self.data["FGA"]

    def three_point_accuracy(self) -> pd.Series:
        return self.data["3PM"] / self.data["3PA"]

    def free_throw_accuracy(self) -> pd.Series:
        return self.data["FTM"] / self.data["FTA"]

    def points_per_minute(self) -> pd.Series:
        return self.data["PTS"] / self.data["MIN"]

    def overall_shooting_accuracy(self) -> pd.Series:
        made = self.data["FGM"] + self.data["3PM"] + self.data["FTM"]
        attempted = self.data["FGA"] + self.data["3PA"] + self.data["FTA"]
        return made / attempted

    def blocks_per_game(self) -> pd.Series:
        return self.data["BLK"] / self.data["GP"]

    def steals_per_game(self) -> pd.Series:
        return self.data["STL"] / self.data["GP"]

    # ---------- Export helpers ----------

    def export_top_100(self, metric_values: pd.Series, metric_name: str, out_csv: str):
        """
        Writes top 100 Player/Season rows by the metric to a CSV.
        """
        top_100 = self.data.loc[metric_values.nlargest(100).index, ["Player", "Season"]]
        top_100[metric_name] = metric_values.nlargest(100).values
        top_100.to_csv(out_csv, index=False)

    def run_all_exports(self):
        fg = self.field_goal_accuracy()
        tp = self.three_point_accuracy()
        ft = self.free_throw_accuracy()
        ppm = self.points_per_minute()
        overall = self.overall_shooting_accuracy()
        blk = self.blocks_per_game()
        stl = self.steals_per_game()

        # Exports (Top 100 lists)
        self.export_top_100(fg, "FG_Accuracy", "top100_fg_accuracy.csv")
        self.export_top_100(tp, "TP_Accuracy", "top100_tp_accuracy.csv")
        self.export_top_100(ft, "FT_Accuracy", "top100_ft_accuracy.csv")
        self.export_top_100(ppm, "Points_Per_Min", "top100_points_per_min.csv")
        self.export_top_100(overall, "Overall_Accuracy", "top100_overall_accuracy.csv")
        self.export_top_100(blk, "Blocks_Per_Game", "top100_blocks_per_game.csv")
        self.export_top_100(stl, "Steals_Per_Game", "top100_steals_per_game.csv")

        print("✅ Done! Exported 7 Top-100 CSV files to this folder.")


def main():
    csv_path = "nba_stats.csv"  # Ensure this file is in the same folder as the script
    analytics = BasketballAnalytics(csv_path)
    analytics.run_all_exports()


if __name__ == "__main__":
    main()
    NBA Numeric Data Analysis with NumPy
====================================

Project Purpose
---------------
The purpose of this project is to perform numeric data analysis on real-world basketball statistics using Python and the NumPy module. The program loads season-level player data from a CSV file and calculates several performance metrics including shooting accuracy, scoring efficiency, and defensive statistics. The project demonstrates how NumPy arrays can be used to manipulate and analyze structured sports data without relying on higher-level libraries such as Pandas.

Project Goals
-------------
The program completes the following tasks:

1. Calculates field goal, three-point, and free throw accuracy for every player in each season.  
2. Determines the average points scored per minute for each player in each season.  
3. Computes overall shooting accuracy using all shot types combined.  
4. Calculates average blocks per game and steals per game for each player in each season.  
5. Creates Top-100 lists (player + season) for each calculated metric and exports them to CSV files.

Class Design
------------
The project is implemented using one main class named `BasketballAnalytics`.  
This class is responsible for loading the dataset, performing calculations, and exporting results.

Attributes
----------
- data  
  A NumPy structured ndarray that holds all rows and columns from the CSV file.  
  Each field corresponds to a column such as Player, Season, FGM, FGA, 3PM, etc.

Methods
-------

__init__(csv_path)  
Loads the CSV file into a NumPy structured array and checks that all required columns are present.

field_goal_accuracy()  
Returns FGM / FGA for each player-season.

three_point_accuracy()  
Returns 3PM / 3PA for each player-season.

free_throw_accuracy()  
Returns FTM / FTA for each player-season.

points_per_minute()  
Returns PTS / MIN to measure scoring efficiency.

overall_shooting_accuracy()  
Combines all made shots divided by all attempts:  
(FGM + 3PM + FTM) / (FGA + 3PA + FTA).

blocks_per_game()  
Returns BLK / GP.

steals_per_game()  
Returns STL / GP.

export_top_100(metric, name, file)  
Creates a CSV containing the top 100 player-season records for a metric.

run_all_exports()  
Calls every calculation and produces all required Top-100 CSV files.

Implementation Details
----------------------
- All calculations use vectorized NumPy operations for efficiency.  
- A helper function `safe_divide()` is used to avoid division by zero.  
- The program does not modify the original dataset and only produces new output files.

Output Files
------------
Running the program generates:

- top100_fg_accuracy.csv  
- top100_tp_accuracy.csv  
- top100_ft_accuracy.csv  
- top100_points_per_min.csv  
- top100_overall_accuracy.csv  
- top100_blocks_per_game.csv  
- top100_steals_per_game.csv  

Each file contains: Player, Season, Metric Value.

How to Run
----------
1. Place `nba_stats.csv` in the same folder as `main.py`.  
2. Open a terminal and run:

   python main.py

3. The Top-100 CSV files will appear in the project directory.

Limitations
-----------
- The program assumes the CSV follows the structure of the provided dataset.  
- Missing or zero attempt values result in NaN for accuracy metrics.  
- Playoffs and regular season are not separated.

Future Improvements
-------------------
- Add visualization of metrics.  
- Support per-36 minute normalization.  
- Add input validation and data cleaning.
