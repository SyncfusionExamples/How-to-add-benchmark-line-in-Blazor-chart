# How to add a benchmark line in Blazor Chart

## Overview

This sample demonstrates how to add a benchmark line to a Syncfusion [Blazor Charts](https://www.syncfusion.com/blazor-components/blazor-charts) component by using the `ChartAnnotations` collection. The chart displays country medal data as a column series and overlays a benchmark indicator using annotation content rendered within the chart area.

The approach allows developers to visually compare actual values against a target threshold without modifying the underlying data series. By combining [`ChartAnnotation`](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Charts.ChartAnnotation.html) and [`ContentTemplate`](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Charts.ChartAnnotation.html#Syncfusion_Blazor_Charts_ChartAnnotation_ContentTemplate), custom HTML content can be positioned precisely within the chart.

## Features

- **Benchmark Line Visualization** - Demonstrates how to add a benchmark or target reference line to a chart for performance comparison.
- **Chart Annotation Support** - Uses chart annotations to display custom benchmark indicators at specific values.
- **Performance Comparison** - Enables users to compare actual data values against predefined goals, targets, or thresholds.
- **Customizable Benchmark Values** - Allows benchmark positions to be configured dynamically based on application requirements.
- **Enhanced Data Analysis** - Improves chart readability by highlighting key reference points within the data.
- **Data-Driven Insights** - Helps users quickly identify whether data points meet, exceed, or fall below target values.
- **Interactive Chart Experience** - Combines benchmark indicators with chart features such as tooltips, legends, and axis configurations.
- **Flexible Chart Configuration** - Demonstrates how to integrate custom visual elements without affecting the underlying data series.
- **Syncfusion Chart Integration** - Showcases the customization capabilities of the Syncfusion Blazor Chart component.
- **Business Reporting Scenario** - Provides a practical solution for displaying KPIs, sales targets, revenue goals, quality metrics, and performance thresholds.


## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`Benchmark.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `Benchmark.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Code examples

The below code example illustrates this.

**Home.razor**

```cshtml

@rendermode InteractiveServer
@using Syncfusion.Blazor.Charts

<SfChart Title="Olympic Medals">
    <ChartPrimaryXAxis ValueType="Syncfusion.Blazor.Charts.ValueType.Category">
    </ChartPrimaryXAxis>
    <ChartAnnotations>
        <ChartAnnotation X="33.94" Y="100"  Region="Regions.Series" CoordinateUnits="Units.Pixel">
            <ContentTemplate>
                <div id="bench-mark">
                    <hr id="test" style="border-top: 2px solid orange;opacity:100%; width: 10000px"/>                        
                </div>                  
            </ContentTemplate>                
        </ChartAnnotation>   
        <ChartAnnotation X="@Country" Y="65" Region="Regions.Series" CoordinateUnits="Units.Point">
            <ContentTemplate  >
                <div style="font-size:90%; opacity:1; color:blue;position: absolute; top: 30px; left:-550px;">Benchmark</div>                
            </ContentTemplate>            
        </ChartAnnotation>
    </ChartAnnotations>
    <ChartSeriesCollection>
        <ChartSeries DataSource="@MedalDetails" XName="Country" YName="Gold" Type="ChartSeriesType.Column">
        </ChartSeries>
    </ChartSeriesCollection>
</SfChart>

@code {

    string Country = "Australia";

    public class ChartData
    {
        public string Country { get; set; }
        public double Gold { get; set; }
    }

    public List<ChartData> MedalDetails = new List<ChartData>
    {
        new ChartData{ Country= "USA", Gold=50  },
        new ChartData{ Country= "China", Gold=40 },
        new ChartData{ Country= "Japan", Gold=70 },
        new ChartData{ Country= "Australia", Gold=60},
        new ChartData{ Country= "France", Gold=50 },
        new ChartData{ Country= "Germany", Gold=40 },
        new ChartData{ Country= "Italy", Gold=40 },
        new ChartData{ Country= "Sweden", Gold=30 }
    };
}

```

The following screenshot illustrates the output of the above code snippet.

**Output:**

 ![](/benchmark.png)

## References

* **Documentation**: https://help.syncfusion.com/chart-sdk/blazor/charts/getting-started
