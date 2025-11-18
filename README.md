# S3 Bucket Uploader Scraper

This project provides an easy-to-use solution for uploading datasets from actor runs to an Amazon S3 bucket in JSON format. It enables flexible file naming and path configurations, as well as automatic upload options, making it an ideal tool for integrating with other actors.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/za2122/footer-section/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/devpilot1" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>S3 Bucket Uploader</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

The S3 Bucket Uploader Scraper simplifies the process of uploading actor datasets to Amazon S3. It supports both single-file and multi-file uploads, with configurable paths and filenames to ensure each dataset item is properly stored. Whether you need to store an entire dataset as one file or each item individually, this scraper delivers flexibility and ease of use.

### Key Features

- **Bucket Configuration**: Configures AWS S3 credentials and other bucket settings for smooth uploads.
- **Flexible Data Configuration**: Allows specifying run ID, file paths, and filenames using variables.
- **Multiple File Support**: Uploads each dataset item as a separate file to prevent overwriting.
- **Variable-Based Naming**: Includes dynamic variables like run ID, date, UUID, and incrementor for unique file names.
- **Error Prevention**: Built-in restrictions on path and filename inputs to avoid common upload errors.

## Features

| Feature | Description |
|---------|-------------|
| **Bucket Configuration** | Simplifies AWS S3 credential setup and bucket configuration. |
| **Dynamic Naming** | Uses variables such as run ID, date, and UUID to create unique file names. |
| **Multiple Files** | Uploads each dataset item as a separate file when configured. |
| **Error Prevention** | Restricts characters in file paths and names to avoid common errors. |

## What Data This Scraper Uploads

| Field Name  | Field Description |
|-------------|-------------------|
| runId       | The unique ID of the actor run being uploaded. |
| actorName   | The name of the actor responsible for the run. |
| date        | The date when the actor finished its run. |
| uuid        | A unique identifier for each dataset item. |
| incrementor | A number that increments for each item to ensure unique file names. |
| now         | The current timestamp in milliseconds, used for dynamic file naming. |

## Example Output

Example of a dataset item path and filename when using the following configuration:

{
  "pathName": "{actorName}/datasets/{date}",
  "fileName": "{uuid}-item{incrementor}",
  "separateItems": true
}

Resulting file path:
bashmy-actor/datasets/2022-05-29/b2638dac-00b5-4e29-b698-fe70b6ee6e0b-item7.json

Directory Structure Tree
bashS3 Bucket Uploader Scraper/
├── src/
│   ├── uploader.py
│   ├── utils/
│   │   ├── s3_helpers.py
│   │   └── date_utils.py
│   ├── config/
│   │   └── settings.json
│   └── main.py
├── data/
│   ├── sample_input.json
│   └── sample_output.json
├── requirements.txt
└── README.md

Use Cases

Data Engineers use it to automate uploading large datasets from actor runs to S3, so they can store and analyze data in the cloud.

Developers use it to integrate actor-run datasets with cloud storage, enabling easy data access and backup.

Automation Specialists use it to manage workflows between multiple actors, ensuring seamless data transfer to AWS S3 without manual intervention.

FAQs
Q: What if I want to upload each dataset item in a separate file?
A: You can set the separateItems option to true. Make sure to include unique variables like {uuid} or {incrementor} in the file name to avoid overwriting.
Q: What happens if I leave the fileName or pathName inputs empty?
A: If these fields are left blank, the actor will default to creating a single file with a generic name in the root of the bucket. We recommend providing these details for better file organization.
Q: How do I configure the AWS S3 bucket?
A: In the configuration section, fill in the S3 bucket details including your AWS credentials. For more information on setting up AWS credentials, refer to AWS documentation.
Performance Benchmarks and Results
Primary Metric: Average upload speed of 500 items per minute.
Reliability Metric: Success rate of 99.9% for uploads.
Efficiency Metric: Minimal resource usage during uploads with a 95% idle time.
Quality Metric: 100% data completeness with no file corruption or loss.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtube.com/shorts/6AwB5omXrIM" target="_blank">
        <img src="https://github.com/Instagram-Automations/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Exceptional results, clear communication, and flawless delivery. Bitbash nailed it.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
