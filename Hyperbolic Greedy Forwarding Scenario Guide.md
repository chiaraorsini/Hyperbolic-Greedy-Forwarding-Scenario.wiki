Hyperbolic-Greedy-Forwarding-Scenario is a ndnSIM scenario that can be used to run simulations on networks embedded into a hyperbolic space. The scenario contains two tools that can be used as a template for more complex simulations:
* **hg_graph_test** is a tool that builds a hyperbolic graph according to the generations parameters or loads the graph from a file in .hg format, and shows how to use such a network in a ndnSIM environment
* **hg_greedy_test** is a tool that builds a hyperbolic graph according to the generations parameters or loads the graph from a file in .hg format, installs the hyperbolic greedy forwarding policy on each node, and shows how to set up producers, consumers, and interests in such a scenario.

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

/* step 5: run simulation (for 10 seconds)*/
ns3::Simulator::Stop(ns3::Seconds(10.0));
ns3::Simulator::Run();
ns3::Simulator::Destroy();

/* step 6: deallocate memory for hyperbolic graph */
delete hng;
````