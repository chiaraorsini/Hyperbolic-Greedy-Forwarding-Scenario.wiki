Hyperbolic-Greedy-Forwarding-Scenario is a ndnSIM scenario that can be used to run simulations on networks embedded into a hyperbolic space. The scenario contains two tools that can be used as templates for more complex simulations.

* **hg_graph_test** is a tool that builds a hyperbolic graph according to the generations parameters or loads the graph from a file in .hg format, and shows how to use such a network in a ndnSIM environment. Below is a snippet of code that explains the main operations to be performed for a successful simulation.

```cpp
/* step 1: load a graph from file */
ns3::ndn::Hg_ndn_graph * hng = new ns3::ndn::Hg_ndn_graph(graph_filename);

/* step 2: get ndn nodes */
ns3::NodeContainer nodes = hng->get_nodes();

/* step 3: install NDN stack on all nodes */
ns3::ndn::StackHelper ndnHelper;
ndnHelper.Install(nodes);      

/* step 4: install ndnGlobalRoutingHelper on all nodes */
ns3::ndn::GlobalRoutingHelper ndnGlobalRoutingHelper;
ndnGlobalRoutingHelper.Install(nodes);  

// CONFIGURE YOUR SIMULATION HERE

/* step 5: run simulation (for 10 seconds)*/
ns3::Simulator::Stop(ns3::Seconds(10.0));
ns3::Simulator::Run();
ns3::Simulator::Destroy();

/* step 6: deallocate memory for hyperbolic graph */
delete hng;
````

* **hg_greedy_test** is a tool that builds a hyperbolic graph according to the generations parameters or loads the graph from a file in .hg format, installs the hyperbolic greedy forwarding policy on each node, and shows how to set up producers, consumers, and interests in such a scenario.  Below is a snippet of code that explains the main operations to be performed for a successful simulation.

```cpp
/* step 1: load a graph from file */
ns3::ndn::Hg_ndn_graph * hng = new ns3::ndn::Hg_ndn_graph(graph_filename);

/* step 2: get ndn nodes */
ns3::NodeContainer nodes = hng->get_nodes();

/* step 3: install NDN stack on all nodes */
ns3::ndn::StackHelper ndnHelper;
ndnHelper.SetForwardingStrategy ("ns3::ndn::fw::Hg_ndn_greedy_strategy");
ndnHelper.Install(nodes);      

/* step 4: install ndnGlobalRoutingHelper on all nodes */
ns3::ndn::GlobalRoutingHelper ndnGlobalRoutingHelper;
ndnGlobalRoutingHelper.Install(nodes);  

/* step 5: create a producer node */
int prod_id = 1; // suppose node 1 is the producer
ns3::ndn::AppHelper producerHelper("ns3::ndn::Producer");
producerHelper.SetPrefix ("/1/prefix"); // each content is prepended by the producer id
producerHelper.SetAttribute ("PayloadSize", ns3::StringValue("1024"));
producerHelper.Install(nodes.Get(prod_id)); 

/* step 6: create a consumer node */
int cons_id = 2; // suppose node 2 is the consumer
ns3::ndn::AppHelper consumerHelper ("ns3::ndn::HGConsumer");  
consumerHelper.SetPrefix("/1/prefix");    
// suppose the prefix is requested once at time 3.0 s
consumerHelper.SetAttribute ("Batches", ns3::StringValue("3.0 s 1"));
consumerHelper.Install(nodes.Get(cons_id));

/* step 7: install route */
hg_install_route(hng, nodes, prod_id, "/1/prefix", ndnGlobalRoutingHelper);


/* step 6: run simulation (for 10 seconds)*/
ns3::Simulator::Stop(ns3::Seconds(10.0));
ns3::Simulator::Run();
ns3::Simulator::Destroy();

/* step 6: deallocate memory for hyperbolic graph */
delete hng;
````
