# Data Visualization

## Assignment 3:Graph 1
    > What software did you use to create your data visualization?
    used Python to create this data visualization. The main packages were pandas for data loading, joining, filtering, reshaping, and normalization, and matplotlib for plotting the final boxplot and province-level points.

    > Who is your intended audience? 
    The intended audience is students, instructors, and readers interested in public health data visualization. The graph could also be useful for public health workers or policy readers who want to compare cumulative COVID-19 vaccination status across Canadian provinces and territories after adjusting for population size.

    > What information or message are you trying to convey with your visualization? 
    The visualization compares current cumulative vaccination status across provinces and territories, normalized as individuals per 100,000 people. Each boxplot summarizes the distribution across provinces for one vaccination category: partial, full, triple, and quadruple vaccination. The overlaid points show the individual provinces, while point size represents population size. The main message is that full and triple vaccination categories generally have higher rates per 100,000 individuals than partial and quadruple vaccination categories, but there is still visible variation between provinces and territories.

    > What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 
    I considered comparison, distribution, individual data visibility, colour, shape, size, and readability. I used boxplots because they summarize the spread, median, and variability of vaccination rates within each vaccine status group. I overlaid individual province points so the viewer can see that the boxplots are not abstract summaries only; they are based on specific provinces and territories. I mapped province to both colour and shape, which helps distinguish provinces without relying only on colour. I mapped population size to point size so that larger provinces are visually differentiated from smaller provinces and territories. I also used a clear title, labelled axes, a white background, and gridlines to make the values easier to read.

    > How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 
    I ensured reproducibility by writing the full workflow in code. The Python script imports the raw dose-specific vaccination datasets, joins them by province and date, calculates the vaccination status categories, reshapes the data into long format, joins the population table, normalizes values per 100,000 people, filters to the most recent entries for each province, and then generates the plot. Because the visualization is produced directly from code, another person with the same data files can rerun the script and reproduce the same graph. If a non-reproducible tool were used, it would be harder to verify the joins, normalization, and filtering steps, and the graph would be more difficult to update or audit.

    > How did you ensure that your data visualization is accessible?  
    I used a clear title, axis labels, and legends so the viewer can identify the vaccination categories, province identities, and population-size encoding. I also used both colour and shape to distinguish provinces, which makes the plot more accessible than using colour alone. The y-axis label specifies that the rates are normalized per 100,000 individuals, reducing the risk that viewers interpret the graph as raw counts. However, because the graph contains many shapes and colours, accessibility could be further improved by also providing the underlying table or a written summary of the most important patterns.

    > Who are the individuals and communities who might be impacted by your visualization?  
    This visualization may affect residents of Canadian provinces and territories, public health workers, policymakers, researchers, and students interpreting vaccination patterns. Smaller and northern communities may be especially affected by how their data are represented, because rates per 100,000 can make small-population regions appear visually distinct. The visualization should therefore be interpreted carefully, without assuming that differences are caused by individual behaviour alone. Differences in eligibility, access, reporting systems, population age structure, geography, and public health policy may all influence the observed vaccination patterns.

    > How did you choose which features of your chosen dataset to include or exclude from your visualization? 
    I included the features needed to compare current vaccination status across regions: province or territory, date, vaccination dose category, number of individuals, full province name, population size, and normalized individuals per 100,000 people. I excluded the full time-series trend because this plot focuses on the most recent vaccination status rather than changes over time. I also excluded daily changes, raw unnormalized totals, and demographic variables because the goal was to compare province-level vaccination categories in a single current snapshot.

    > What ‘underwater labour’ contributed to your final data visualization product?
    Public health agencies, clinics, governments, data managers, and reporting systems collected and maintained the vaccination data. Population data also had to be collected, cleaned, and matched to province and territory codes. The course materials and original assignment dataset were prepared by instructors and data maintainers. Software developers created and maintained Python, pandas, matplotlib, and the tools used to run the notebook. My own underwater labour included importing the files, translating the R workflow into Python, checking the joins, calculating normalized values, choosing plot encodings, formatting the legends, and testing the graph so that it matched the intended 2.3.0 visualization.


### Code
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.lines import Line2D
from pathlib import Path

data_dir = Path(".")

def load_dose(dose_number):
    file_name = f"vaccine_administration_dose_{dose_number}_pt.csv"
    dose_name = f"dose{dose_number}"
    df = pd.read_csv(data_dir / file_name)
    df["date"] = pd.to_datetime(df["date"])
    df[dose_name] = pd.to_numeric(df["value"], errors="coerce")
    df["value_daily"] = pd.to_numeric(df["value_daily"], errors="coerce")
    df = df.loc[(df[dose_name] != 0) & (df["value_daily"] != 0), ["region", "date", dose_name]]
    return df

dose1 = load_dose(1)
dose2 = load_dose(2)
dose3 = load_dose(3)
dose4 = load_dose(4)

vaccine_wide = (
    dose1
    .merge(dose2, on=["region", "date"], how="outer")
    .merge(dose3, on=["region", "date"], how="outer")
    .merge(dose4, on=["region", "date"], how="outer")
)

for col in ["dose1", "dose2", "dose3", "dose4"]:
    vaccine_wide[col] = vaccine_wide[col].fillna(0)

vaccine_wide["dose4_status"] = vaccine_wide["dose4"]
vaccine_wide["dose3_status"] = vaccine_wide["dose3"] - vaccine_wide["dose4"]
vaccine_wide["dose2_status"] = vaccine_wide["dose2"] - vaccine_wide["dose3"]
vaccine_wide["dose1_status"] = vaccine_wide["dose1"] - vaccine_wide["dose2"]

vaccine_merged = (
    vaccine_wide[["region", "date", "dose1_status", "dose2_status", "dose3_status", "dose4_status"]]
    .rename(columns={
        "region": "province",
        "dose1_status": "dose1",
        "dose2_status": "dose2",
        "dose3_status": "dose3",
        "dose4_status": "dose4"
    })
    .melt(
        id_vars=["province", "date"],
        value_vars=["dose1", "dose2", "dose3", "dose4"],
        var_name="status",
        value_name="individuals"
    )
)

status_order = ["dose1", "dose2", "dose3", "dose4"]
status_labels = ["Partial", "Full", "Triple", "Quadruple"]

vaccine_merged["status"] = pd.Categorical(
    vaccine_merged["status"],
    categories=status_order,
    ordered=True
)

province_info = pd.read_csv(data_dir / "prov_map.csv")
province_info["pop"] = pd.to_numeric(province_info["pop"], errors="coerce")

vaccine_merged_pop = (
    province_info[["region", "name_canonical", "pop"]]
    .rename(columns={"region": "province"})
    .merge(vaccine_merged, on="province", how="outer")
)

vaccine_merged_pop["date"] = pd.to_datetime(vaccine_merged_pop["date"])

vaccine_merged_pop_filtered = (
    vaccine_merged_pop
    .dropna(subset=["date", "status", "individuals", "pop"])
    .sort_values(["province", "date", "status"])
    .groupby("province", group_keys=False)
    .tail(4)
    .copy()
)

vaccine_merged_pop_filtered["per_100k_individuals"] = np.ceil(
    (vaccine_merged_pop_filtered["individuals"] / vaccine_merged_pop_filtered["pop"]) * 100000
).astype(int)

province_curr_vaccine = (
    vaccine_merged_pop_filtered
    .assign(
        province=lambda x: x["province"].astype("category"),
        name_canonical=lambda x: x["name_canonical"].astype("category")
    )
    .rename(columns={"name_canonical": "Province"})
)

province_curr_vaccine["status"] = pd.Categorical(
    province_curr_vaccine["status"],
    categories=status_order,
    ordered=True
)

province_curr_vaccine = province_curr_vaccine.sort_values(["status", "Province"]).reset_index(drop=True)

fig, ax = plt.subplots(figsize=(14, 10))

box_data = [
    province_curr_vaccine.loc[
        province_curr_vaccine["status"] == status,
        "per_100k_individuals"
    ].values
    for status in status_order
]

ax.boxplot(
    box_data,
    positions=np.arange(len(status_order)),
    widths=0.7,
    patch_artist=True,
    showfliers=False,
    boxprops=dict(facecolor="white", edgecolor="0.2", linewidth=1.2),
    medianprops=dict(color="0.2", linewidth=2),
    whiskerprops=dict(color="0.2", linewidth=1.2),
    capprops=dict(color="0.2", linewidth=1.2)
)

provinces = sorted(province_curr_vaccine["Province"].dropna().unique())
markers = ["o", "^", "+", "x", "D", "v", "s", "*", "d", "P", "X", "h", "8", "<", ">"]
colors = plt.cm.hsv(np.linspace(0, 1, len(provinces), endpoint=False))

province_to_marker = dict(zip(provinces, markers[:len(provinces)]))
province_to_color = dict(zip(provinces, colors))
x_positions = dict(zip(status_order, np.arange(len(status_order))))

pop_min = province_curr_vaccine["pop"].min()
pop_max = province_curr_vaccine["pop"].max()

def pop_to_size(pop):
    return np.interp(pop, [pop_min, pop_max], [40, 500])

for _, row in province_curr_vaccine.iterrows():
    ax.scatter(
        x_positions[row["status"]],
        row["per_100k_individuals"],
        s=pop_to_size(row["pop"]),
        marker=province_to_marker[row["Province"]],
        facecolors="none",
        edgecolors=province_to_color[row["Province"]],
        linewidths=2,
        zorder=3
    )

ax.set_xticks(np.arange(len(status_order)))
ax.set_xticklabels(status_labels, fontsize=16)
ax.set_xlabel("Current Vaccine Status", fontsize=18)
ax.set_ylabel(r"Individuals per $10^5$", fontsize=18)
ax.set_title(r"March 21$^{st}$ 2023 updated cumulative vaccination rate", fontsize=22, pad=16)

ax.tick_params(axis="y", labelsize=14)
ax.grid(True, axis="both", color="#e6e6e6", linewidth=1)
ax.set_axisbelow(True)

for spine in ax.spines.values():
    spine.set_visible(True)
    spine.set_color("0.4")

province_handles = [
    Line2D(
        [0],
        [0],
        marker=province_to_marker[province],
        color="none",
        markerfacecolor="none",
        markeredgecolor=province_to_color[province],
        markeredgewidth=1.8,
        markersize=10,
        linestyle="None",
        label=province
    )
    for province in provinces
]

province_legend = ax.legend(
    handles=province_handles,
    title="Province",
    loc="upper left",
    bbox_to_anchor=(1.02, 0.95),
    frameon=False,
    fontsize=12,
    title_fontsize=16
)

ax.add_artist(province_legend)

pop_ticks = np.linspace(pop_min, pop_max, 5)

pop_handles = [
    plt.scatter(
        [],
        [],
        s=pop_to_size(pop),
        color="black",
        label=f"{pop:.1e}"
    )
    for pop in pop_ticks
]

ax.legend(
    handles=pop_handles,
    title="Population\nSize",
    loc="lower left",
    bbox_to_anchor=(1.02, 0.05),
    frameon=False,
    fontsize=12,
    title_fontsize=16,
    labelspacing=1.2
)

plt.tight_layout()
plt.savefig("plot_2_3_0_python.png", dpi=300, bbox_inches="tight")
plt.show()

