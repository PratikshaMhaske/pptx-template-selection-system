Approach

The system extracts meaningful content and metadata from the input PPTX file using the python-pptx library. Extracted metadata includes text content and layout information such as element positions.

Multiple templates are analyzed by inspecting slide layouts and placeholder structures. Each template is evaluated based on the presence of title placeholders, body placeholders, subtitle placeholders, and layouts that support structured content.

A scoring function assigns points to templates based on these characteristics. The template with the highest score is automatically selected.

Finally, a new presentation is generated using the selected template. Extracted content is organized into a structured layout and inserted into the slide to produce the final presentation.

Libraries Used
- python-pptx
- json
- os

**- Author**

**Er. Pratiksha Mhaske**

**LinkedIn: https://www.linkedin.com/in/pratiksha-mhaske-173643387**

**GitHub: https://github.com/PratikshaMhaske**
