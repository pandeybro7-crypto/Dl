```jsx
import React, { useState, useEffect } from 'react';
import { 
  BarChart, Bar, LineChart, Line, PieChart, Pie, Cell, XAxis, YAxis, CartesianGrid, Tooltip, ResponsiveContainer,
  Users, Briefcase, DollarSign, TrendingUp, Calendar, MessageSquare, Settings, Menu, X, Plus, Search, Filter, ChevronDown
} from 'lucide-react';

const App = () => {
  const [activeTab, setActiveTab] = useState('dashboard');
  const [sidebarOpen, setSidebarOpen] = useState(true);
  const [searchTerm, setSearchTerm] = useState('');
  const [filterStatus, setFilterStatus] = useState('all');

  // Mock data
  const [clients] = useState([
    { id: 1, name: 'Acme Corp', industry: 'Technology', revenue: 2500000, status: 'active', growth: 15 },
    { id: 2, name: 'Global Inc', industry: 'Manufacturing', revenue: 4200000, status: 'active', growth: 8 },
    { id: 3, name: 'Summit Partners', industry: 'Finance', revenue: 1800000, status: 'inactive', growth: -3 },
    { id: 4, name: 'Horizon LLC', industry: 'Healthcare', revenue: 3100000, status: 'active', growth: 12 },
    { id: 5, name: 'Pinnacle Group', industry: 'Consulting', revenue: 950000, status: 'prospect', growth: 22 },
    { id: 6, name: 'Vertex Solutions', industry: 'Technology', revenue: 1750000, status: 'active', growth: 18 },
  ]);

  const [projects] = useState([
    { id: 1, name: 'Digital Transformation', client: 'Acme Corp', progress: 75, deadline: '2024-03-15', budget: 150000 },
    { id: 2, name: 'Process Optimization', client: 'Global Inc', progress: 45, deadline: '2024-04-20', budget: 85000 },
    { id: 3, name: 'Cloud Migration', client: 'Horizon LLC', progress: 90, deadline: '2024-02-28', budget: 120000 },
    { id: 4, name: 'Market Expansion', client: 'Pinnacle Group', progress: 30, deadline: '2024-05-10', budget: 65000 },
  ]);

  const [tasks] = useState([
    { id: 1, title: 'Client onboarding meeting', assignee: 'Sarah Johnson', dueDate: '2024-02-10', priority: 'high', completed: false },
    { id: 2, title: 'Financial report analysis', assignee: 'Mike Chen', dueDate: '2024-02-12', priority: 'medium', completed: true },
    { id: 3, title: 'System security audit', assignee: 'Alex Rodriguez', dueDate: '2024-02-15', priority: 'high', completed: false },
    { id: 4, title: 'Team training session', assignee: 'Lisa Park', dueDate: '2024-02-18', priority: 'low', completed: false },
  ]);

  const [revenueData] = useState([
    { month: 'Jan', revenue: 125000, expenses: 85000 },
    { month: 'Feb', revenue: 142000, expenses: 92000 },
    { month: 'Mar', revenue: 138000, expenses: 88000 },
    { month: 'Apr', revenue: 156000, expenses: 95000 },
    { month: 'May', revenue: 168000, expenses: 102000 },
    { month: 'Jun', revenue: 182000, expenses: 110000 },
  ]);

  const [clientDistribution] = useState([
    { name: 'Active', value: 4, color: '#10B981' },
    { name: 'Prospects', value: 1, color: '#F59E0B' },
    { name: 'Inactive', value: 1, color: '#EF4444' },
  ]);

  const filteredClients = clients.filter(client => {
    const matchesSearch = client.name.toLowerCase().includes(searchTerm.toLowerCase()) || 
                          client.industry.toLowerCase().includes(searchTerm.toLowerCase());
    const matchesFilter = filterStatus === 'all' || client.status === filterStatus;
    return matchesSearch && matchesFilter;
  });

  const stats = [
    { title: 'Total Clients', value: clients.length, icon: Users, change: '+12%', color: 'bg-blue-500' },
    { title: 'Active Projects', value: projects.length, icon: Briefcase, change: '+5%', color: 'bg-green-500' },
    { title: 'Monthly Revenue', value: '$182K', icon: DollarSign, change: '+8.5%', color: 'bg-purple-500' },
    { title: 'Growth Rate', value: '12.4%', icon: TrendingUp, change: '+2.1%', color: 'bg-orange-500' },
  ];

  const Sidebar = () => (
    <div className={`${sidebarOpen ? 'w-64' : 'w-20'} bg-gray-900 text-white transition-all duration-300 ease-in-out flex-shrink-0`}>
      <div className="p-6 flex items-center justify-between">
        {sidebarOpen && <h1 className="text-xl font-bold">BusinessPro</h1>}
        <button 
          onClick={() => setSidebarOpen(!sidebarOpen)}
          className="p-2 rounded-lg hover:bg-gray-700 transition-colors"
        >
          {sidebarOpen ? <X size={20} /> : <Menu size={20} />}
        </button>
      </div>
      
      <nav className="mt-8">
        {[
          { id: 'dashboard', label: 'Dashboard', icon: TrendingUp },
          { id: 'clients', label: 'Clients', icon: Users },
          { id: 'projects', label: 'Projects', icon: Briefcase },
          { id: 'tasks', label: 'Tasks', icon: CheckSquare },
          { id: 'calendar', label: 'Calendar', icon: Calendar },
          { id: 'messages', label: 'Messages', icon: MessageSquare },
          { id: 'settings', label: 'Settings', icon: Settings },
        ].map(item => (
          <button
            key={item.id}
            onClick={() => setActiveTab(item.id)}
            className={`w-full flex items-center px-6 py-3 text-left transition-colors ${
              activeTab === item.id ? 'bg-blue-600 text-white' : 'text-gray-300 hover:bg-gray-700'
            }`}
          >
            <item.icon size={20} />
            {sidebarOpen && <span className="ml-3">{item.label}</span>}
          </button>
        ))}
      </nav>
    </div>
  );

  const Dashboard = () => (
    <div className="space-y-8">
      {/* Stats Grid */}
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
        {stats.map((stat, index) => (
          <div key={index} className="bg-white p-6 rounded-xl shadow-sm border border-gray-100">
            <div className="flex items-center justify-between">
              <div>
                <p className="text-sm font-medium text-gray-600">{stat.title}</p>
                <p className="text-2xl font-bold text-gray-900 mt-1">{stat.value}</p>
                <p className="text-sm text-green-600 mt-1">{stat.change} this month</p>
              </div>
              <div className={`${stat.color} p-3 rounded-lg`}>
                <stat.icon size={24} className="text-white" />
              </div>
            </div>
          </div>
        ))}
      </div>

      {/* Charts Row */}
      <div className="grid grid-cols-1 lg:grid-cols-2 gap-8">
        {/* Revenue Chart */}
        <div className="bg-white p-6 rounded-xl shadow-sm border border-gray-100">
          <h3 className="text-lg font-semibold text-gray-900 mb-4">Revenue & Expenses</h3>
          <div className="h-80">
            <ResponsiveContainer width="100%" height="100%">
              <LineChart data={revenueData}>
                <CartesianGrid strokeDasharray="3 3" stroke="#f0f0f0" />
                <XAxis dataKey="month" stroke="#888" />
                <YAxis stroke="#888" />
                <Tooltip 
                  contentStyle={{ backgroundColor: '#fff', border: '1px solid #e5e7eb', borderRadius: '8px' }}
                  formatter={(value) => `$${value.toLocaleString()}`}
                />
                <Line type="monotone" dataKey="revenue" stroke="#3B82F6" strokeWidth={3} dot={{ r: 4 }} />
                <Line type="monotone" dataKey="expenses" stroke="#EF4444" strokeWidth={3} dot={{ r: 4 }} />
              </LineChart>
            </ResponsiveContainer>
          </div>
        </div>

        {/* Client Distribution */}
        <div className="bg-white p-6 rounded-xl shadow-sm border border-gray-100">
          <h3 className="text-lg font-semibold text-gray-900 mb-4">Client Status</h3>
          <div className="h-80">
            <ResponsiveContainer width="100%" height="100%">
              <PieChart>
                <Pie
                  data={clientDistribution}
                  cx="50%"
                  cy="50%"
                  labelLine={false}
                  outerRadius={100}
                  fill="#8884d8"
                  dataKey="value"
                  label={({ name, percent }) => `${name} ${(percent * 100).toFixed(0)}%`}
                >
                  {clientDistribution.map((entry, index) => (
                    <Cell key={`cell-${index}`} fill={entry.color} />
                  ))}
                </Pie>
                <Tooltip formatter={(value) => `${value} clients`} />
              </PieChart>
            </ResponsiveContainer>
          </div>
        </div>
      </div>

      {/* Recent Activity */}
      <div className="bg-white p-6 rounded-xl shadow-sm border border-gray-100">
        <h3 className="text-lg font-semibold text-gray-900 mb-4">Recent Activity</h3>
        <div className="space-y-4">
          {[
            { user: 'Sarah Johnson', action: 'completed project', target: 'Digital Transformation', time: '2 hours ago', color: 'bg-green-100 text-green-800' },
            { user: 'Mike Chen', action: 'added new client', target: 'Vertex Solutions', time: '4 hours ago', color: 'bg-blue-100 text-blue-800' },
            { user: 'Alex Rodriguez', action: 'updated task', target: 'System security audit', time: '6 hours ago', color: 'bg-yellow-100 text-yellow-800' },
            { user: 'Lisa Park', action: 'scheduled meeting', target: 'Team training session', time: '1 day ago', color: 'bg-purple-100 text-purple-800' },
          ].map((activity, index) => (
            <div key={index} className="flex items-center p-3 border-b border-gray-100 last:border-0">
              <div className={`w-2 h-2 rounded-full ${activity.color.split(' ')[0]}`}></div>
              <div className="ml-3 flex-1">
                <p className="text-sm text-gray-900">
                  <span className="font-medium">{activity.user}</span> {activity.action} <span className="font-medium">{activity.target}</span>
                </p>
                <p className="text-xs text-gray-500">{activity.time}</p>
              </div>
            </div>
          ))}
        </div>
      </div>
    </div>
  );

  const Clients = () => (
    <div className="space-y-6">
      <div className="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4">
        <h2 className="text-2xl font-bold text-gray-900">Clients</h2>
        <div className="flex flex-col sm:flex-row gap-4 w-full sm:w-auto">
          <div className="relative">
            <Search className="absolute left-3 top-1/2 transform -translate-y-1/2 text-gray-400" size={20} />
            <input
              type="text"
              placeholder="Search clients..."
              value={searchTerm}
              onChange={(e) => setSearchTerm(e.target.value)}
              className="pl-10 pr-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent w-full sm:w-64"
            />
          </div>
          <div className="flex items-center gap-2">
            <Filter size={20} className="text-gray-400" />
            <select
              value={filterStatus}
              onChange={(e) => setFilterStatus(e.target.value)}
              className="border border-gray-300 rounded-lg px-3 py-2 focus:ring-2 focus:ring-blue-500 focus:border-transparent"
            >
              <option value="all">All Status</option>
              <option value="active">Active</option>
              <option value="prospect">Prospects</option>
              <option value="inactive">Inactive</option>
            </select>
          </div>
          <button className="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700 transition-colors flex items-center gap-2">
            <Plus size={16} />
            Add Client
          </button>
        </div>
      </div>

      <div className="bg-white rounded-xl shadow-sm border border-gray-100 overflow-hidden">
        <div className="overflow-x-auto">
          <table className="w-full">
            <thead className="bg-gray-50 border-b border-gray-200">
              <tr>
                <th className="text-left py-4 px-6 font-semibold text-gray-700">Client</th>
                <th className="text-left py-4 px-6 font-semibold text-gray-700">Industry</th>
                <th className="text-left py-4 px-6 font-semibold text-gray-700">Revenue</th>
                <th className="text-left py-4 px-6 font-semibold text-gray-700">Status</th>
                <th className="text-left py-4 px-6 font-semibold text-gray-700">Growth</th>
                <th className="text-left py-4 px-6 font-semibold text-gray-700">Actions</th>
              </tr>
            </thead>
            <tbody className="divide-y divide-gray-200">
              {filteredClients.map(client => (
                <tr key={client.id} className="hover:bg-gray-50 transition-colors">
                  <td className="py-4 px-6">
                    <div className="font-medium text-gray-900">{client.name}</div>
                  </td>
                  <td className="py-4 px-6 text-gray-600">{client.industry}</td>
                  <td className="py-4 px-6 font-medium text-gray-900">${client.revenue.toLocaleString()}</td>
                  <td className="py-4 px-6">
                    <span className={`inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium ${
                      client.status === 'active' ? 'bg-green-100 text-green-800' :
                      client.status === 'prospect' ? 'bg-yellow-100 text-yellow-800' :
                      'bg-red-100 text-red-800'
                    }`}>
                      {client.status.charAt(0).toUpperCase() + client.status.slice(1)}
                    </span>
                  </td>
                  <td className="py-4 px-6">
                    <div className={`flex items-center ${
                      client.growth >= 0 ? 'text-green-600' : 'text-red-600'
                    }`}>
                      {client.growth >= 0 ? '↑' : '↓'} {Math.abs(client.growth)}%
                    </div>
                  </td>
                  <td className="py-4 px-6">
                    <button className="text-blue-600 hover:text-blue-800 font-medium text-sm">View</button>
                  </td>
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      </div>
    </div>
  );

  const Projects = () => (
    <div className="space-y-6">
      <div className="flex justify-between items-center">
        <h2 className="text-2xl font-bold text-gray-900">Projects</h2>
        <button className="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700 transition-colors flex items-center gap-2">
          <Plus size={16} />
          New Project
        </button>
      </div>

      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-2 gap-6">
        {projects.map(project => (
          <div key={project.id} className="bg-white p-6 rounded-xl shadow-sm border border-gray-100 hover:shadow-md transition-shadow">
            <div className="flex justify-between items-start mb-4">
              <h3 className="text-lg font-semibold text-gray-900">{project.name}</h3>
              <span className="text-sm text-gray-500">{project.client}</span>
            </div>
            
            <div className="mb-4">
              <div className="flex justify-between text-sm text-gray-600 mb-1">
                <span>Progress</span>
                <span>{project.progress}%</span>
              </div>
              <div className="w-full bg-gray-200 rounded-full h-2">
                <div 
                  className="bg-blue-600 h-2 rounded-full transition-all duration-300"
                  style={{ width: `${project.progress}%` }}
                ></div>
              </div>
            </div>

            <div className="grid grid-cols-2 gap-4 text-sm">
              <div>
                <span className="text-gray-500">Deadline:</span>
                <span className="ml-1 font-medium">{project.deadline}</span>
              </div>
              <div>
                <span className="text-gray-500">Budget:</span>
                <span className="ml-1 font-medium">${project.budget.toLocaleString()}</span>
              </div>
            </div>

            <div className="mt-4 pt-4 border-t border-gray-100">
              <button className="text-blue-600 hover:text-blue-800 font-medium text-sm">View Details</button>
            </div>
          </div>
        ))}
      </div>

      {/* Project Analytics */}
      <div className="bg-white p-6 rounded-xl shadow-sm border border-gray-100">
        <h3 className="text-lg font-semibold text-gray-900 mb-4">Project Performance</h3>
        <div className="h-80">
          <ResponsiveContainer width="100%" height="100%">
            <BarChart data={projects.map(p => ({ ...p, name: p.name.split(' ')[0] }))}>
              <CartesianGrid strokeDasharray="3 3" stroke="#f0f0f0" />
              <XAxis dataKey="name" stroke="#888" />
              <YAxis stroke="#888" />
              <Tooltip 
                contentStyle={{ backgroundColor: '#fff', border: '1px solid #e5e7eb', borderRadius: '8px' }}
                formatter={(value) => value + '%'}
              />
              <Bar dataKey="progress" fill="#3B82F6" radius={[4, 4, 0, 0]} />
            </BarChart>
          </ResponsiveContainer>
        </div>
      </div>
    </div>
  );

  const Tasks = () => (
    <div className="space-y-6">
      <div className="flex justify-between items-center">
        <h2 className="text-2xl font-bold text-gray-900">Tasks</h2>
        <button className="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700 transition-colors flex items-center gap-2">
          <Plus size={16} />
          Add Task
        </button>
      </div>

      <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
        {/* To Do */}
        <div className="bg-gray-50 rounded-xl p-6">
          <h3 className="text-lg font-semibold text-gray-900 mb-4">To Do</h3>
          <div className="space-y-3">
            {tasks.filter(t => !t.completed).map(task => (
              <div key={task.id} className="bg-white p-4 rounded-lg shadow-sm">
                <div className="flex items-start justify-between mb-2">
                  <h4 className="font-medium text-gray-900 text-sm">{task.title}</h4>
                  <span className={`text-xs px-2 py-1 rounded-full ${
                    task.priority === 'high' ? 'bg-red-100 text-red-800' :
                    task.priority === 'medium' ? 'bg-yellow-100 text-yellow-800' :
                    'bg-green-100 text-green-800'
                  }`}>
                    {task.priority}
                  </span>
                </div>
                <div className="flex justify-between text-xs text-gray-500">
                  <span>{task.assignee}</span>
                  <span>{task.dueDate}</span>
                </div>
              </div>
            ))}
          </div>
        </div>

        {/* In Progress */}
        <div className="bg-gray-50 rounded-xl p-6">
          <h3 className="text-lg font-semibold text-gray-900 mb-4">In Progress</h3>
          <div className="space-y-3">
            <div className="bg-white p-4 rounded-lg shadow-sm opacity-50">
              <div className="flex items-start justify-between mb-2">
                <h4 className="font-medium text-gray-900 text-sm">Client onboarding meeting</h4>
                <span className="text-xs px-2 py-1 rounded-full bg-blue-100 text-blue-800">high</span>
              </div>
              <div className="flex justify-between text-xs text-gray-500">
                <span>Sarah Johnson</span>
                <span>2024-02-10</span>
              </div>
            </div>
          </div>
        </div>

        {/* Completed */}
        <div className="bg-gray-50 rounded-xl p-6">
          <h3 className="text-lg font-semibold text-gray-900 mb-4">Completed</h3>
          <div className="space-y-3">
            {tasks.filter(t => t.completed).map(task => (
              <div key={task.id} className="bg-white p-4 rounded-lg shadow-sm opacity-70">
          
