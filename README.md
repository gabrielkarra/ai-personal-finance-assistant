# ai-personal-finance-assistant
import React, { useState } from 'react';
import { BarChart, Bar, LineChart, Line, PieChart, Pie, XAxis, YAxis, CartesianGrid, Tooltip, Legend, ResponsiveContainer } from 'recharts';
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from "/components/ui/card";
import { Button } from "/components/ui/button";
import { Input } from "/components/ui/input";
import { Label } from "/components/ui/label";

const AIPersonalFinanceAssistant = () => {
  // Mock financial data
  const [spendingData] = useState([
    { name: 'Jan', amount: 2400 },
    { name: 'Feb', amount: 1398 },
    { name: 'Mar', amount: 9800 },
    { name: 'Apr', amount: 3908 },
    { name: 'May', amount: 4800 },
    { name: 'Jun', amount: 3800 },
  ]);

  const [categoryData] = useState([
    { name: 'Housing', value: 35 },
    { name: 'Food', value: 25 },
    { name: 'Transportation', value: 15 },
    { name: 'Entertainment', value: 10 },
    { name: 'Other', value: 15 },
  ]);

  const [budgetData] = useState([
    { category: 'Housing', budgeted: 1500, spent: 1450 },
    { category: 'Food', budgeted: 600, spent: 550 },
    { category: 'Transportation', budgeted: 300, spent: 320 },
    { category: 'Entertainment', budgeted: 200, spent: 250 },
    { category: 'Savings', budgeted: 500, spent: 500 },
  ]);

  const [chatMessages, setChatMessages] = useState([
    { id: 1, sender: 'ai', text: 'Hello! I\'m your AI finance assistant. How can I help you today?' },
  ]);
  const [inputMessage, setInputMessage] = useState('');

  const handleSendMessage = () => {
    if (inputMessage.trim()) {
      const newMessage = { id: Date.now(), sender: 'user', text: inputMessage };
      setChatMessages([...chatMessages, newMessage]);
      setInputMessage('');
      
      // Simulate AI response after a delay
      setTimeout(() => {
        const aiResponse = { id: Date.now(), sender: 'ai', text: 'I can analyze your spending patterns and suggest ways to optimize your budget. Would you like me to review your expenses from last month?' };
        setChatMessages(prev => [...prev, aiResponse]);
      }, 1000);
    }
  };

  return (
    <div className="min-h-screen bg-background text-foreground">
      {/* Header */}
      <header className="bg-primary text-primary-foreground py-4 px-6 shadow-md">
        <div className="container mx-auto flex justify-between items-center">
          <h1 className="text-2xl font-bold">FinAI Assistant</h1>
          <nav>
            <ul className="flex space-x-6">
              <li><a href="#" className="hover:underline">Dashboard</a></li>
              <li><a href="#" className="hover:underline">Expenses</a></li>
              <li><a href="#" className="hover:underline">Budget</a></li>
              <li><a href="#" className="hover:underline">Goals</a></li>
            </ul>
          </nav>
          <Button variant="secondary">Sign In</Button>
        </div>
      </header>

      <main className="container mx-auto p-6">
        {/* Dashboard Overview */}
        <section className="mb-8">
          <h2 className="text-3xl font-bold mb-6">Financial Dashboard</h2>
          <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
            <Card>
              <CardHeader>
                <CardTitle className="text-lg">Total Balance</CardTitle>
              </CardHeader>
              <CardContent>
                <p className="text-2xl font-bold text-primary">$12,456.78</p>
                <p className="text-muted-foreground">+2.5% from last month</p>
              </CardContent>
            </Card>
            <Card>
              <CardHeader>
                <CardTitle className="text-lg">Monthly Spending</CardTitle>
              </CardHeader>
              <CardContent>
                <p className="text-2xl font-bold text-primary">$3,210.45</p>
                <p className="text-muted-foreground">-5% from last month</p>
              </CardContent>
            </Card>
            <Card>
              <CardHeader>
                <CardTitle className="text-lg">Investment Value</CardTitle>
              </CardHeader>
              <CardContent>
                <p className="text-2xl font-bold text-primary">$45,678.90</p>
                <p className="text-muted-foreground">+8.2% from last month</p>
              </CardContent>
            </Card>
          </div>
        </section>

        {/* Charts Section */}
        <section className="grid grid-cols-1 lg:grid-cols-2 gap-8 mb-8">
          <Card>
            <CardHeader>
              <CardTitle>Monthly Spending Trend</CardTitle>
              <CardDescription>Your spending over the past 6 months</CardDescription>
            </CardHeader>
            <CardContent>
              <div className="h-80">
                <ResponsiveContainer width="100%" height="100%">
                  <LineChart data={spendingData}>
                    <CartesianGrid strokeDasharray="3 3" />
                    <XAxis dataKey="name" />
                    <YAxis />
                    <Tooltip />
                    <Legend />
                    <Line type="monotone" dataKey="amount" stroke="hsl(var(--primary))" activeDot={{ r: 8 }} />
                  </LineChart>
                </ResponsiveContainer>
              </div>
            </CardContent>
          </Card>

          <Card>
            <CardHeader>
              <CardTitle>Spending by Category</CardTitle>
              <CardDescription>Breakdown of your expenses</CardDescription>
            </CardHeader>
            <CardContent>
              <div className="h-80">
                <ResponsiveContainer width="100%" height="100%">
                  <PieChart>
                    <Pie
                      data={categoryData}
                      cx="50%"
                      cy="50%"
                      labelLine={false}
                      label={({ name, percent }) => `${name} ${(percent * 100).toFixed(0)}%`}
                      outerRadius={80}
                      fill="#8884d8"
                      dataKey="value"
                    >
                    </Pie>
                    <Tooltip />
                  </PieChart>
                </ResponsiveContainer>
              </div>
            </CardContent>
          </Card>
        </section>

        {/* Budget Tracking */}
        <section className="mb-8">
          <Card>
            <CardHeader>
              <CardTitle>Budget Performance</CardTitle>
              <CardDescription>Track your spending against budget</CardDescription>
            </CardHeader>
            <CardContent>
              <div className="h-80">
                <ResponsiveContainer width="100%" height="100%">
                  <BarChart
                    data={budgetData}
                    margin={{ top: 20, right: 30, left: 20, bottom: 5 }}
                  >
                    <CartesianGrid strokeDasharray="3 3" />
                    <XAxis dataKey="category" />
                    <YAxis />
                    <Tooltip />
                    <Legend />
                    <Bar dataKey="budgeted" fill="hsl(var(--primary))" />
                    <Bar dataKey="spent" fill="hsl(var(--accent))" />
                  </BarChart>
                </ResponsiveContainer>
              </div>
            </CardContent>
          </Card>
        </section>

        {/* AI Assistant Section */}
        <section>
          <Card>
            <CardHeader>
              <CardTitle>AI Finance Assistant</CardTitle>
              <CardDescription>Get personalized financial advice</CardDescription>
            </CardHeader>
            <CardContent>
              <div className="h-96 border rounded-lg p-4 mb-4 overflow-y-auto bg-muted/20">
                {chatMessages.map((message) => (
                  <div
                    key={message.id}
                    className={`mb-4 ${message.sender === 'ai' ? 'text-left' : 'text-right'}`}
                  >
                    <div
                      className={`inline-block p-3 rounded-lg max-w-xs md:max-w-md ${
                        message.sender === 'ai'
                          ? 'bg-secondary text-secondary-foreground'
                          : 'bg-primary text-primary-foreground'
                      }`}
                    >
                      {message.text}
                    </div>
                  </div>
                ))}
              </div>
              <div className="flex space-x-2">
                <Input
                  type="text"
                  value={inputMessage}
                  onChange={(e) => setInputMessage(e.target.value)}
                  placeholder="Ask a financial question..."
                  onKeyPress={(e) => e.key === 'Enter' && handleSendMessage()}
                />
                <Button onClick={handleSendMessage}>Send</Button>
              </div>
            </CardContent>
          </Card>
        </section>
      </main>

      <footer className="bg-muted py-6 mt-12">
        <div className="container mx-auto px-6">
          <p className="text-center text-muted-foreground">
            © 2023 FinAI Assistant. All rights reserved.
          </p>
        </div>
      </footer>
    </div>
  );
};

export default AIPersonalFinanceAssistant;
