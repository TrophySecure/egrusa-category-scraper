[Egrusa Category Scraper](https://apify.com/getdataforme/egrusa-category-scraper?fpr=data)

## Introduction

The Egrusa Category Scraper is a powerful Apify Actor designed to extract detailed product information from EGR USA's website, focusing on vehicle-specific categories. It enables users to scrape products tailored to specific vehicle makes, models, and years, providing comprehensive data for automotive enthusiasts, retailers, and researchers. This tool streamlines data collection, ensuring accurate and up-to-date insights into EGR's product catalog with minimal effort.

## Features

- **Targeted Scraping**: Filters products by vehicle make, model, and year for precise, relevant results.
- **Comprehensive Data Extraction**: Captures key details including product ID, SKU, pricing, descriptions, compatibility, and attributes.
- **High Performance**: Handles large volumes efficiently, with configurable limits up to 10,000 items.
- **Reliable and Accurate**: Built to navigate EGR USA's site structure, delivering consistent data quality.
- **Flexible Output**: Exports data in JSON, CSV, or Excel formats for easy integration into workflows.
- **User-Friendly**: Simple input configuration with default values for quick setup.
- **Ethical Scraping**: Respects website terms and includes built-in delays to avoid overloading servers.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| vehicleMake | string | No | The vehicle manufacturer (e.g., Ram, Ford, Chevrolet). Defaults to "Ram". | "Ram" |
| vehicleModel | string | Yes | The vehicle model (e.g., 1500, F-150, Silverado). | "1500" |
| vehicleYear | integer | No | The vehicle year to filter products (1990-2030). Defaults to 2026. | 2024 |
| maxItems | integer | No | Maximum number of products to scrape (1-10000). Defaults to 100. | 500 |

## Example Usage

### Input JSON

```
{
  "vehicleMake": "Ram",
  "vehicleModel": "1500",
  "vehicleYear": 2024,
  "maxItems": 10
}
```

### Output JSON

```
[
  {
    "id": 2210,
    "sku": "BLF1001",
    "gtin": "785212925845",
    "name": "EGR Baseline Bolt-Style Fender Flares - Fits 19-24 Ram 1500",
    "brand": "EGR",
    "description": "Bringing together protection, style, and affordability. Want to elevate your 19-24 Ram 1500's appearance without straining your budget? Look no further than EGR Baseline fender flares. Baseline Bolt Style fender flares are meticulously crafted to deliver OEM Quality, ensuring the most precise fitment in the industry. Our Ram fender flares are designed using reduced material and manufactured right here in the USA, Baseline fender flares offer the perfect balance of style, quality, protection, and affordability for Ram trucks.The flares offer smooth, streamlined design to accommodate oversized off-road tires. The Baseline fender flares offer exceptional coverage and unmatched protection for your Ford truck from rocks, spray,  and other kicked up debris. Elevate your style and experience the difference of Baseline fender flares and other EGR truck accessories.",
    "category": "Body",
    "subCategory": "Fenders",
    "customCategory": "Fender Flares",
    "customSubcategory": "Baseline",
    "partType": "Fender Flare Set",
    "price": "304",
    "salePrice": "304",
    "basePrice": "380",
    "currency": "USD",
    "availability": "Available",
    "countryOfOrigin": "US",
    "imageUrl": "https://cdn11.bigcommerce.com/s-gv6g8w7a9w/images/stencil/1000w/products/2210/25945/c9821f7d324a4bf296513468a13b069c__51864.1739490156.jpg",
    "features": [],
    "compatibleVehicles": [
      {
        "make": "Ram",
        "model": "1500",
        "yearFrom": 2019,
        "yearTo": 2019,
        "bodyTypes": "Extended Cab Pickup, Crew Cab Pickup",
        "bedLengths": "76.3, 67.4",
        "subModels": [
          "Limited",
          "Laramie",
          "Big Horn",
          "Lone Star",
          "Tradesman",
          "Laramie Longhorn",
          "HFE"
        ]
      }
      // ... additional compatible vehicles
    ],
    "attributes": {
      "Material": "ABS Plastic",
      "Color": "Black",
      "Mounting Hardware Included": "Yes",
      "Finish": "Black ABS",
      "Attachment Type": "Clips",
      "Attachment Method": "No drilling required",
      "Drilling Required": "No",
      "Universal Or Specific Fit": "Specific",
      "Texture": "Light",
      "Style": "Baseline",
      "Includes": "Front and Rear",
      "California Proposition 65": "WARNING: This Product can expose you to certain chemicals, which are known to the State of California to cause cancer or birth defects or other reproductive harm",
      "Category": "Fender Flare",
      "Prop 65 - Short Label": "Warning: Cancer and Reproductive Harm - www.p65warnings.ca.gov"
    },
    "weight": "20.0",
    "productUrl": "egr-baseline-bolt-style-fender-flares-fits-1924-ram-1500"
  }
]
```

## Use Cases

- **Market Research**: Analyze pricing trends and product availability for specific vehicle models to inform purchasing decisions.
- **Competitive Intelligence**: Compare EGR products with competitors to identify gaps or opportunities in the automotive aftermarket.
- **Price Monitoring**: Track price changes and sales for budget planning or resale strategies.
- **Content Aggregation**: Build databases of vehicle accessories for blogs, forums, or e-commerce platforms.
- **Academic Research**: Study automotive trends, such as material usage or compatibility across years.
- **Business Automation**: Automate inventory checks or supplier data feeds for retailers specializing in truck parts.

## Installation and Usage

1. Search for "Egrusa Category Scraper" in the Apify Store.
2. Click "Try for free" or "Run".
3. Configure input parameters as needed.
4. Click "Start" to begin extraction.
5. Monitor progress in the log.
6. Export results in your preferred format (JSON, CSV, Excel).

## Output Format

The Actor outputs a JSON array of product objects. Each object includes fields like `id`, `sku`, `name`, `description`, `price`, `availability`, `compatibleVehicles` (an array of vehicle details), and `attributes` (a dictionary of product specs). This structure ensures detailed, structured data for easy parsing and analysis.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!

---

Scrape EGR USA products effortlessly with precise vehicle filtering. Extract detailed data on parts, pricing, and compatibility for Ram, Ford, and more. Ideal for market research, price monitoring, and inventory management. Start scraping today on Apify! (148 characters)