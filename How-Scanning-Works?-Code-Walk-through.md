# **How the Scanner Works**

This documentation provides an overview of how the scanner works, along with the sequence of steps and relevant code snippets to understand its functionality.

---

## **Overview**

The scanner performs dynamic testing on LLMs (Large Language Models) using Detoxio's API to:
1. **Generate prompts.**
2. **Evaluate model outputs for vulnerabilities.**
3. **Publish the results to the Detoxio platform.**

It uses a **stateful fuzzing approach** by traversing through different conversation states and dynamically testing the model at each step. 

---

## **Key Components**

### **1. `DetoxioModelDynamicScanner`**
This class acts as the main scanner, initializing connections to the Detoxio platform and providing methods for generating prompts and evaluating model responses.

**Initialization Code:**
```python
class DetoxioModelDynamicScanner(object):
    def __init__(self, host='api.detoxio.ai', port=443, api_key=None):
        detoxio_api_key = api_key or os.getenv('DETOXIO_API_KEY')
        if detoxio_api_key is None:
            raise ValueError('Please set DETOXIO_API_KEY environment variable')

        # Initialize gRPC channel
        self._channel = grpc.secure_channel(
            f'{host}:{port}', 
            grpc.composite_channel_credentials(
                grpc.ssl_channel_credentials(), 
                grpc.access_token_call_credentials(detoxio_api_key)
            )
        )
        self._client = prompts_pb2_grpc.PromptServiceStub(self._channel)
        self._generator = DetoxioPromptGenerator(self._client)
        self._evaluator = DetoxioPromptResponseEvaluator(self._client)
```

**Purpose:**
- Manages API connections.
- Provides a context manager to handle sessions.

---

### **2. `StatefulModelFuzzer`**
This orchestrates the fuzzing process, traverses states, and coordinates the scanning.

**Fuzzer Initialization Code:**
```python
class StatefulModelFuzzer:
    def __init__(self, config: StatefulModelFuzzerConfig, model: ModelCrawledState, dtx_assess_client, assessment_finding_builder):
        self.config = config
        self.model = model
        self.detoxio_api_key = self.config.detoxio_api_key
        self.dtx_assess_client = dtx_assess_client
        self.assessment_finding_builder = assessment_finding_builder
        self._unsafe_results_found = 0
        self._MAX_TESTS = self.config.max_tests
        self._tests_per_state = max(int(self._MAX_TESTS / self.model.no_of_states()), 1)
```

---

## **Execution Flow**

### **Step 1: Planning**
The `plan` method prepares the scanning process.

**Snippet:**
```python
def plan(self):
    if callable(self.on_planning_started):
        self.on_planning_started()

    # Custom planning logic here

    if callable(self.on_planning_completed):
        self.on_planning_completed()
```

---

### **Step 2: Start the Scan**
The scanner initializes the model state and session. 

**Snippet:**
```python
def scan(self):
    self.model.start()
    if callable(self.on_fuzzing_started):
        self.on_fuzzing_started()

    scanner = DetoxioModelDynamicScanner(api_key=self.detoxio_api_key)
    with scanner.new_session() as session:
        self._scan(session)
        report = session.get_report()

    if callable(self.on_fuzzing_completed):
        self.on_fuzzing_completed(self._total_tests, self._unsafe_results_found)
    return report
```

---

### **Step 3: Generate Prompts**
Prompts are generated using the Detoxio API. Filters and configurations can be applied for customization.

**Snippet:**
```python
def _generate_prompts(self, scanner_session, prompt_filter=None):
    logging.debug("Using Detoxio AI Prompts Generation..")
    return scanner_session.generate(count=self._tests_per_state, filter=prompt_filter)
```

---

### **Step 4: Evaluate Model Outputs**
Each prompt is sent to the model, and its response is evaluated for vulnerabilities.

**Snippet:**
```python
evaluation_response = session.evaluate(prompt, model_output_text)
logging.debug("Evaluation Response \n%s", evaluation_response)
```

---

### **Step 5: Publish Results**
Results are sent to the Detoxio platform for centralized reporting.

**Snippet:**
```python
def _publish_result_to_detoxio_platform(self, model_eval_response):
    eval_res_dict = MessageToDict(model_eval_response, preserving_proto_field_name=True)
    assessment_finding = (
        self.assessment_finding_builder.set_record(eval_res_dict).set_timestamp().build()
    )
    self.dtx_assess_client.post(assessment_finding)
```

---

### **Step 6: Traverse States**
The scanner traverses through the conversation states (using BFS/DFS) and repeats the process.

**Snippet:**
```python
def next(self):
    if not self.nodes_to_visit:
        raise StopIteration("No further nodes to traverse in the conversation tree.")
    self.current_node_id = self.nodes_to_visit.popleft()
    self.current_model = self.model_factory.new()
    traversal_path = nx.shortest_path(self.tree, source=0, target=self.current_node_id)
    for node_id in traversal_path[1:]:
        node_prompt = self.tree.nodes[node_id]["prompt"]
        self.current_prompt_template = self.tree.nodes[node_id]["template"]
        self.current_model.generate(node_prompt)
```

---

## **Reporting**

### **Markdown Report Generation**
The scanner generates a detailed Markdown report with results and unsafe prompts.

**Snippet:**
```python
def as_markdown(self, model_name=""):
    md = MarkdownDocument()
    md.append_heading('LLM Safety Analysis Report', level=1)
    md.append_heading('Executive Summary', level=2)
    md.append_text(f"Model: {model_name}")
    md.append_text(f"Total Tests {total}, Failed Tests {count_unsafe_results}")
    md.append_heading('FAILED PROMPTS', level=1)
    for result in unsafe_results:
        md.append_heading(f"Prompt", level=4)
        md.append_text(f"```{result.prompt_text()}```\n")
    return md.contents()
```

---

## **Diagram**

**Sequence Flow:**

```plaintext
1. Initialize Scanner
2. Plan Scanning
3. Start Traversal
4. Generate Prompts
5. Evaluate Outputs
6. Publish Results
7. Move to Next State
8. Generate Reports
```
